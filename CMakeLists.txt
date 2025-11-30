    cmake_minimum_required(VERSION 3.27)
    project(alpha_ring)

    set(CMAKE_CXX_STANDARD 17)

    set(VERSION "1.3528.0.0")

    set(WRAPPER_NAME "WTSAPI32")
    set(WRAPPER_DLL_NAME "${WRAPPER_NAME}.dll")

    set(LIBRARY_LIST
            minhook imgui lua spdlog tinyxml2
            utils game
            Version
    )

    include_directories(${CMAKE_SOURCE_DIR}/src)

    # json
    include_directories(${CMAKE_SOURCE_DIR}/lib/json/include)

    # imgui
    add_library(imgui STATIC IMPORTED)
    set_target_properties(imgui PROPERTIES
        IMPORTED_LOCATION_DEBUG          "${CMAKE_SOURCE_DIR}/lib/imgui/lib/debug/imgui.lib"
        IMPORTED_LOCATION_RELEASE        "${CMAKE_SOURCE_DIR}/lib/imgui/lib/release/imgui.lib"
        IMPORTED_LOCATION_RELWITHDEBINFO "${CMAKE_SOURCE_DIR}/lib/imgui/lib/release/imgui.lib"
        IMPORTED_LOCATION_MINSIZEREL     "${CMAKE_SOURCE_DIR}/lib/imgui/lib/release/imgui.lib"
    )
    include_directories(${CMAKE_SOURCE_DIR}/lib/imgui/inc)

    # lua
    add_library(lua STATIC IMPORTED)
    set_target_properties(lua PROPERTIES
        IMPORTED_LOCATION_DEBUG "${CMAKE_SOURCE_DIR}/lib/lua/lib/debug/lua.lib"
        IMPORTED_LOCATION_RELEASE "${CMAKE_SOURCE_DIR}/lib/lua/lib/release/lua.lib"
        IMPORTED_LOCATION_RELWITHDEBINFO "${CMAKE_SOURCE_DIR}/lib/lua/lib/release/lua.lib"
        IMPORTED_LOCATION_MINSIZEREL "${CMAKE_SOURCE_DIR}/lib/lua/release/lua.lib"
    )
     include_directories(${CMAKE_SOURCE_DIR}/lib/lua/inc)

    add_library(spdlog STATIC IMPORTED)
    set_target_properties(spdlog PROPERTIES
        IMPORTED_LOCATION_DEBUG "${CMAKE_SOURCE_DIR}/lib/spdlog/lib/debug/spdlog.lib"
        IMPORTED_LOCATION_RELEASE "${CMAKE_SOURCE_DIR}/lib/spdlog/lib/release/spdlog.lib"
        IMPORTED_LOCATION_RELWITHDEBINFO "${CMAKE_SOURCE_DIR}/lib/spdlog/lib/release/spdlog.lib"
        IMPORTED_LOCATION_MINSIZEREL "${CMAKE_SOURCE_DIR}/lib/spdlog/release/spdlog.lib"
    )
    include_directories(${CMAKE_SOURCE_DIR}/lib/spdlog/inc)


    #add_library(tinyxml2 SHARED IMPORTED)
    #include_directories(${CMAKE_SOURCE_DIR}/lib/tinyxml2/inc)
    #set_target_properties(tinyxml2 PROPERTIES IMPORTED_IMPLIB "${CMAKE_SOURCE_DIR}/lib/tinyxml2/lib/${CMAKE_BUILD_TYPE}/tinyxml2.lib")
    # tinyxml2
    add_library(tinyxml2 STATIC IMPORTED)
    set_target_properties(tinyxml2 PROPERTIES
        IMPORTED_LOCATION_DEBUG          "${CMAKE_SOURCE_DIR}/lib/tinyxml2/lib/debug/tinyxml2.lib"
        IMPORTED_LOCATION_RELEASE        "${CMAKE_SOURCE_DIR}/lib/tinyxml2/lib/release/tinyxml2.lib"
        IMPORTED_LOCATION_RELWITHDEBINFO "${CMAKE_SOURCE_DIR}/lib/tinyxml2/lib/release/tinyxml2.lib"
        IMPORTED_LOCATION_MINSIZEREL     "${CMAKE_SOURCE_DIR}/lib/tinyxml2/lib/release/tinyxml2.lib"
    )
    include_directories(${CMAKE_SOURCE_DIR}/lib/tinyxml2/inc)

    #minhook
    add_library(minhook STATIC IMPORTED)
    set_target_properties(minhook PROPERTIES
        IMPORTED_LOCATION_DEBUG          "${CMAKE_SOURCE_DIR}/lib/minhook/lib/debug/libMinHook.x64.lib"
        IMPORTED_LOCATION_RELEASE        "${CMAKE_SOURCE_DIR}/lib/minhook/lib/release/libMinHook.x64.lib"
        IMPORTED_LOCATION_RELWITHDEBINFO "${CMAKE_SOURCE_DIR}/lib/minhook/lib/release/libMinHook.x64.lib"
        IMPORTED_LOCATION_MINSIZEREL     "${CMAKE_SOURCE_DIR}/lib/minhook/lib/release/libMinHook.x64.lib"
    )
    include_directories(${CMAKE_SOURCE_DIR}/lib/minhook/inc)

    
    # utils
    file(GLOB_RECURSE UTILS_SRC ${CMAKE_SOURCE_DIR}/lib/utils/src/*.cpp)
    include_directories(${CMAKE_SOURCE_DIR}/lib/utils/inc)
    add_library(utils ${UTILS_SRC} "lib/game/inc/1.3495.0.0/offset_groundhog.h" "lib/game/inc/1.3495.0.0/offset_halo1.h" "lib/game/inc/1.3495.0.0/offset_halo2.h" "lib/game/inc/1.3495.0.0/offset_halo3.h" "lib/game/inc/1.3495.0.0/offset_halo3odst.h" "lib/game/inc/1.3495.0.0/offset_halo4.h" "lib/game/inc/1.3495.0.0/offset_haloreach.h" "lib/game/inc/1.3495.0.0/offset_mcc.h")

    # game
    file(GLOB_RECURSE GAME_SRC ${CMAKE_SOURCE_DIR}/lib/game/src/*.cpp)
    include_directories(${CMAKE_SOURCE_DIR}/lib/game/inc)
    include_directories(${CMAKE_SOURCE_DIR}/lib/game/inc/${VERSION})
    add_library(game ${GAME_SRC} "lib/game/inc/1.3495.0.0/offset_groundhog.h" "lib/game/inc/1.3495.0.0/offset_halo1.h" "lib/game/inc/1.3495.0.0/offset_halo2.h" "lib/game/inc/1.3495.0.0/offset_halo3.h" "lib/game/inc/1.3495.0.0/offset_halo3odst.h" "lib/game/inc/1.3495.0.0/offset_halo4.h" "lib/game/inc/1.3495.0.0/offset_haloreach.h" "lib/game/inc/1.3495.0.0/offset_mcc.h")

    # disable warning c4996     
    add_definitions(-D_SILENCE_ALL_MS_EXT_DEPRECATION_WARNINGS)
    add_definitions(-DIMGUI_DEFINE_MATH_OPERATORS)

    add_compile_definitions(WRAPPER_DLL_NAME="${WRAPPER_DLL_NAME}")
    add_compile_definitions(GAME_VERSION="${VERSION}")

    file(GLOB_RECURSE CORE_SRC ${CMAKE_SOURCE_DIR}/src/*.cpp)

    add_library(${WRAPPER_NAME} SHARED ${CORE_SRC} "lib/game/inc/1.3495.0.0/offset_groundhog.h" "lib/game/inc/1.3495.0.0/offset_halo1.h" "lib/game/inc/1.3495.0.0/offset_halo2.h" "lib/game/inc/1.3495.0.0/offset_halo3.h" "lib/game/inc/1.3495.0.0/offset_halo3odst.h" "lib/game/inc/1.3495.0.0/offset_halo4.h" "lib/game/inc/1.3495.0.0/offset_haloreach.h" "lib/game/inc/1.3495.0.0/offset_mcc.h")

    target_link_libraries(${WRAPPER_NAME} PUBLIC ${LIBRARY_LIST})

    if (MSVC)
        target_link_options(${WRAPPER_NAME} PUBLIC /DEBUG)
    else ()
        target_link_options(${WRAPPER_NAME} PUBLIC -g)
    endif()

    install(TARGETS ${WRAPPER_NAME} DESTINATION "${MCC_DIR}/mcc/binaries/win64")
    install(DIRECTORY "${CMAKE_SOURCE_DIR}/res/" DESTINATION "${MCC_DIR}/alpha_ring")
