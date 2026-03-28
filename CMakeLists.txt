cmake_minimum_required(VERSION 3.16)

project(cremniy-codeeditor LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets)

add_library(cremniy-codeeditor STATIC
    src/core/FileDataBuffer.cpp
    src/core/LineCache.cpp
    src/core/LineIndex.cpp
    src/core/UTF8Decoder.cpp
    src/widgets/CustomCodeEditor.cpp
    src/widgets/LineNumberArea.cpp
    third_party/QCodeEditor/src/QCECompleter.cpp
    third_party/QCodeEditor/src/QCXXHighlighter.cpp
    third_party/QCodeEditor/src/QCodeEditor.cpp
    third_party/QCodeEditor/src/QFramedTextAttribute.cpp
    third_party/QCodeEditor/src/QJSONHighlighter.cpp
    third_party/QCodeEditor/src/QLanguage.cpp
    third_party/QCodeEditor/src/QLineNumberArea.cpp
    third_party/QCodeEditor/src/QStyleSyntaxHighlighter.cpp
    third_party/QCodeEditor/src/QSyntaxStyle.cpp
    third_party/QCodeEditor/resources/codeeditor_res.qrc
)

target_include_directories(cremniy-codeeditor PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/include/core
    ${CMAKE_CURRENT_SOURCE_DIR}/include/widgets
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party/QCodeEditor/include
)

target_link_libraries(cremniy-codeeditor PUBLIC Qt6::Widgets)
