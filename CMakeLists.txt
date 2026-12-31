if(CONFIG_SHIELD_TORABO_TSUKI_LP_LEFT OR CONFIG_SHIELD_TORABO_TSUKI_LP_RIGHT)
  zephyr_library()
  zephyr_include_directories(${APPLICATION_SOURCE_DIR}/include)
  zephyr_library_sources(src/board.c src/mini_trackpad_init_reg.c)
endif()
if(CONFIG_SHIELD_TORABO_TSUKI_LP_LEFT AND CONFIG_ZMK_SPLIT_BLE AND CONFIG_ZMK_INPUT_SPLIT)
  # A single BLE response can include the descriptors of both inputs.
  # Patch only the generated copy for the left BLE central.
  function(torabo_dual_input)
    set(src "${APPLICATION_SOURCE_DIR}/src/split/bluetooth/central.c")
    set(out "${APPLICATION_BINARY_DIR}/torabo_ble_central.c")
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${src}")
    file(READ "${src}" code)
    set(marker "bool subscribed = slot->run_behavior_handle")
    set(fix [=[
/* Process each input on a separate discovery request. */
    if (params->type == BT_GATT_DISCOVER_STD_CHAR_DESC ||
        bt_uuid_cmp(attr->uuid, BT_UUID_GATT_CPF) == 0) {
        if (attr->handle < params->end_handle) {
            params->start_handle = attr->handle + 1;
            int err = bt_gatt_discover(conn, params);
            if (err) {
                LOG_ERR("Split input discovery failed (%d)", err);
            }
        }
        return BT_GATT_ITER_STOP;
    }
    ]=])
    get_target_property(sources app SOURCES)
    string(REGEX MATCHALL "${marker}" matches "${code}")
    list(LENGTH matches count)
    if(NOT count EQUAL 1 OR NOT src IN_LIST sources)
      message(FATAL_ERROR "Review torabo BLE patch for this ZMK version")
    endif()
    string(REPLACE "${marker}" "${fix}${marker}" code "${code}")
    file(CONFIGURE OUTPUT "${out}" CONTENT "@code@" @ONLY)
    string(REPLACE "${src}" "${out}" sources "${sources}")
    set_property(TARGET app PROPERTY SOURCES "${sources}")
  endfunction()
  cmake_language(DEFER DIRECTORY "${APPLICATION_SOURCE_DIR}" CALL torabo_dual_input)
endif()
if(CONFIG_ZMK_HID_REPORT_TYPE_HKRO AND CONFIG_ZMK_BEHAVIOR_METADATA)
  function(torabo_fix_lang)
    set(src "${APPLICATION_SOURCE_DIR}/src/behavior.c")
    set(out "${APPLICATION_BINARY_DIR}/torabo_behavior.c")
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${src}")
    file(READ "${src}" code)
    string(REPLACE "usage_id > ZMK_HID_KEYBOARD_NKRO_MAX_USAGE"
                   "usage_id > ZMK_HID_KEYBOARD_MAX_USAGE" code "${code}")
    file(CONFIGURE OUTPUT "${out}" CONTENT "@code@" @ONLY)
    get_target_property(sources app SOURCES)
    list(TRANSFORM sources REPLACE "^(.*[/])?src/behavior[.]c$" "${out}")
    set_property(TARGET app PROPERTY SOURCES "${sources}")
  endfunction()
  cmake_language(DEFER DIRECTORY "${APPLICATION_SOURCE_DIR}" CALL torabo_fix_lang)
endif()

# torabo-tsuki LP: use the automatic BLE timeout only during the first ESB session.
if((CONFIG_SHIELD_TORABO_TSUKI_LP_LEFT OR CONFIG_SHIELD_TORABO_TSUKI_LP_RIGHT)
   AND CONFIG_ZMK_NEMU_LINK_BOOT_ESB AND CONFIG_ZMK_NEMU_LINK_AUTO_BLE)
  function(torabo_boot_ble)
    get_property(root GLOBAL PROPERTY NEMU_LINK_CCM_SOURCE_ROOT)
    set(src "${root}/src/link/link_esb.c")
    set(out "${APPLICATION_BINARY_DIR}/torabo_boot_link.c")
    get_property(libs GLOBAL PROPERTY ZEPHYR_LIBS)
    list(FILTER libs INCLUDE REGEX "(^|__)zmk-feature-nemu-link$")
    list(LENGTH libs count)
    if(NOT count EQUAL 1 OR NOT EXISTS "${src}")
      message(FATAL_ERROR "torabo: cannot locate nemu-link. Review boot BLE patch.")
    endif()
    get_target_property(sources "${libs}" SOURCES)
    set(matches "${sources}")
    list(FILTER matches INCLUDE REGEX "(^|/)src/link/link_esb[.]c$")
    list(LENGTH matches count)
    if(NOT count EQUAL 1)
      message(FATAL_ERROR "torabo: unexpected nemu-link source list")
    endif()
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${src}")
    file(READ "${src}" code)
    foreach(marker IN ITEMS
        "static uint64_t dongle_confirmed_ms;"
        "return now - dongle_confirmed_ms >="
        "dongle_confirmed_ms = peripheral.confirmed_ms;"
        "enabled = value;"
        "!IS_ENABLED(CONFIG_ZMK_NEMU_LINK_AUTO_BLE)")
      string(FIND "${code}" "${marker}" first)
      string(FIND "${code}" "${marker}" last REVERSE)
      if(first LESS 0 OR NOT first EQUAL last)
        message(FATAL_ERROR "torabo: review boot BLE patch at ${marker}")
      endif()
    endforeach()
    string(REPLACE "static uint64_t dongle_confirmed_ms;"
        "static uint64_t dongle_confirmed_ms;\nstatic bool torabo_boot_probe = true;" code "${code}")
    string(REPLACE "return now - dongle_confirmed_ms >="
        "return torabo_boot_probe && now - dongle_confirmed_ms >=" code "${code}")
    # The first accepted ACK or a transport stop ends the check until reboot.
    string(REPLACE "dongle_confirmed_ms = peripheral.confirmed_ms;"
        "torabo_boot_probe = false;" code "${code}")
    string(REPLACE "enabled = value;"
        "enabled = value;\n    if (!value) { torabo_boot_probe = false; }" code "${code}")
    string(REPLACE "!IS_ENABLED(CONFIG_ZMK_NEMU_LINK_AUTO_BLE)"
        "!torabo_boot_probe" code "${code}")
    file(CONFIGURE OUTPUT "${out}" CONTENT "@code@" @ONLY)
    list(TRANSFORM sources REPLACE "^(.*[/])?src/link/link_esb[.]c$" "${out}")
    set_property(TARGET "${libs}" PROPERTY SOURCES "${sources}")
    target_include_directories("${libs}" PRIVATE "${root}/src/link")
  endfunction()
  cmake_language(DEFER DIRECTORY "${APPLICATION_SOURCE_DIR}" CALL torabo_boot_ble)
endif()