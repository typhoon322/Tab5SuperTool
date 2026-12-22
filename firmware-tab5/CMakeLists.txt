cmake_minimum_required(VERSION 3.16)

set(TAB5_SECRETS_H "${CMAKE_CURRENT_LIST_DIR}/secrets.h")
set(TAB5_WIFI_SECRETS_H "${CMAKE_CURRENT_LIST_DIR}/main/wifi_secrets.h")
if(EXISTS "${TAB5_SECRETS_H}")
    if(NOT DEFINED TAB5_MAC_HOST OR TAB5_MAC_HOST STREQUAL "")
        set(TAB5_MAC_HOST "192.168.50.11")
    endif()
    execute_process(
        COMMAND python3 "${CMAKE_CURRENT_LIST_DIR}/tools/gen_wifi_secrets.py"
                --secrets "${TAB5_SECRETS_H}"
                --out "${TAB5_WIFI_SECRETS_H}"
                --mac-host "${TAB5_MAC_HOST}"
        RESULT_VARIABLE TAB5_SECRETS_RC
    )
    if(NOT TAB5_SECRETS_RC EQUAL 0)
        message(FATAL_ERROR "Wi-Fi credentials missing from firmware-tab5/secrets.h")
    endif()
elseif(NOT EXISTS "${TAB5_WIFI_SECRETS_H}")
    message(FATAL_ERROR "Copy firmware-tab5/secrets.h.example to firmware-tab5/secrets.h and fill in Wi-Fi credentials")
endif()

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(tab5_conversation_ui)
