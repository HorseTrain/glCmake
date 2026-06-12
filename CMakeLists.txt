cmake_minimum_required(VERSION 3.5)

function(include_opengl_libraries WORKING_PROJECT)

    function(validate_execution RESULT_CODE MESSAGE)

        if (NOT (${RESULT_CODE} EQUAL "0"))
            message(FATAL_ERROR "${MESSAGE}")
        endif()

    endfunction()

    function(clone_git_repo URL GIT_NAME)

        set(DIR "${CMAKE_CURRENT_BINARY_DIR}")

        message("Cloning git repo from ${URL} to ${DIR}...")

        execute_process(
            COMMAND git clone ${URL}
            WORKING_DIRECTORY ${DIR}
            RESULT_VARIABLE RESULT_CODE 
        )

        validate_execution(${RESULT_CODE} "Unable to clone \"${URL}\", with error code \"${RESULT_CODE}\".")

        message("Cloned git repo at ${URL}")

    endfunction()

    function(download_file_from URL)

        set(DIR "${CMAKE_CURRENT_BINARY_DIR}")

        message("Downloading file from ${URL}...")

        execute_process(
            COMMAND curl -LO ${URL}
            WORKING_DIRECTORY ${DIR}
            RESULT_VARIABLE RESULT_CODE 
        )

        validate_execution(${RESULT_CODE} "Unable to download \"${URL}\", with error code \"${RESULT_CODE}\".")

    endfunction()

    function(build_other_cmake CMAKE_PATH BUILD_PATH)

        message("Building CMakeList from ${BUILD_PATH}...")

        execute_process(
            COMMAND cmake ${CMAKE_PATH}
            WORKING_DIRECTORY ${BUILD_PATH}
            RESULT_VARIABLE RESULT_CODE 
            OUTPUT_VARIABLE RESULT_MESSAGE
        )

        validate_execution(${RESULT_CODE} "Unable to build project in path \"${CMAKE_PATH}\" to path \"${BUILD_PATH}\" with error message \"${RESULT_MESSAGE}\"")

        message("Finished building CMakeList from ${BUILD_PATH}.")

    endfunction()

    function(compile_library PATH)

        message("Compiling from ${PATH}...")

        execute_process(
            COMMAND cmake --build .
            WORKING_DIRECTORY ${PATH}
            RESULT_VARIABLE RESULT_CODE 
            OUTPUT_VARIABLE RESULT_MESSAGE
        )
        
        validate_execution(${RESULT_CODE} "Unable to compile code at path \"${PATH}\" with result code \"${RESULT_CODE}\" and message \"${RESULT_MESSAGE}\".")

        message("Finished compiling from ${PATH}.")

    endfunction()

    function(setup_glew_glfw GLFW_LIB_PATH GLFW_INCLUDE_DIRECTORY GLEW_LIB_PATH GLEW_INCLUDE_DIRECTORY GLM_INCLUDE_DIRECTORY)

        set(BUILD_DIR "${CMAKE_CURRENT_BINARY_DIR}")

        set(GLFW_BUILD_DIRECTORY "${BUILD_DIR}/glfw/")
        set(GLFW_CMAKE_LIST_PATH "${BUILD_DIR}/glfw/") 

        if (NOT (EXISTS "${BUILD_DIR}/glfw"))
            clone_git_repo("https://github.com/glfw/glfw" "GLFW")

            file(MAKE_DIRECTORY ${GLFW_BUILD_DIRECTORY})

            build_other_cmake(${GLFW_CMAKE_LIST_PATH} ${GLFW_BUILD_DIRECTORY} )
            compile_library(${GLFW_BUILD_DIRECTORY})

        endif()

        if (NOT (EXISTS "${BUILD_DIR}/glm"))
            clone_git_repo("https://github.com/g-truc/glm" "glm")
        endif()

        set(GLEW_FILE "glew-2.3.1")
        set(GLEW_FILE_EXTENSION ".zip")

        set(GLEW_BUILD_DIRECTORY "${BUILD_DIR}/glew_build/")
        set(GLEW_CMAKE_LIST_PATH "${BUILD_DIR}/${GLEW_FILE}/build/cmake")

        if (NOT (EXISTS "${BUILD_DIR}/${GLEW_FILE}"))
            download_file_from("https://github.com/nigels-com/glew/releases/download/glew-2.3.1/${GLEW_FILE}${GLEW_FILE_EXTENSION}")

            file(
                ARCHIVE_EXTRACT
                INPUT "${CMAKE_CURRENT_BINARY_DIR}/${GLEW_FILE}${GLEW_FILE_EXTENSION}"
                DESTINATION "${CMAKE_CURRENT_BINARY_DIR}/"
            ) 

            file(MAKE_DIRECTORY ${GLEW_BUILD_DIRECTORY})

            build_other_cmake(${GLEW_CMAKE_LIST_PATH} ${GLEW_BUILD_DIRECTORY})
            compile_library(${GLEW_BUILD_DIRECTORY})

        endif()

        set(${GLFW_LIB_PATH} "${GLFW_BUILD_DIRECTORY}src" PARENT_SCOPE)
        set(${GLEW_INCLUDE_DIRECTORY} "${BUILD_DIR}/${GLEW_FILE}/include" PARENT_SCOPE)

        set(${GLEW_LIB_PATH} "${GLEW_BUILD_DIRECTORY}lib/" PARENT_SCOPE)
        set(${GLFW_INCLUDE_DIRECTORY} "${GLFW_BUILD_DIRECTORY}include" PARENT_SCOPE)

        set(${GLM_INCLUDE_DIRECTORY} "${BUILD_DIR}/glm/" PARENT_SCOPE)
    endfunction()

    setup_glew_glfw(GLFW_LIB_PATH GLFW_INCLUDE_PATH GLEW_LIB_PATH GLEW_INCLUDE_PATH GLM_INCLUDE_DIRECTORY)

    message("GLFW library at ${GLFW_LIB_PATH}")
    message("GLFW include at ${GLFW_INCLUDE_PATH}")

    message("GLEW library at ${GLEW_LIB_PATH}")
    message("GLEW include at ${GLEW_INCLUDE_PATH}")

    message("GLM include at ${GLM_INCLUDE_DIRECTORY}")

    target_include_directories(${WORKING_PROJECT} PUBLIC ${GLFW_INCLUDE_PATH} ${GLEW_INCLUDE_PATH} ${GLM_INCLUDE_DIRECTORY})

    if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
        target_link_libraries(${WORKING_PROJECT} PRIVATE "${GLEW_LIB_PATH}/libGLEW.a" "${GLFW_LIB_PATH}/libglfw3.a" GL X11 dl)
    elseif(WIN32)
        
        target_link_libraries(${WORKING_PROJECT} PRIVATE "${GLEW_LIB_PATH}/Debug/glew32d.lib" "${GLFW_LIB_PATH}/Debug/glfw3.lib" opengl32.lib)

        file(COPY "${GLEW_LIB_PATH}/../bin/Debug/glew32d.dll" DESTINATION "${CMAKE_CURRENT_BINARY_DIR}/Debug/")
    
    endif()

endfunction()

#https://github.com/g-truc/glm

project(
    test 
    VERSION 1.0
    LANGUAGES CXX
)

add_executable(
    test
    entry.cpp
)

include_opengl_libraries(test)