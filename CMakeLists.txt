# CMakeの最小バージョンを指定
cmake_minimum_required(VERSION 4.0)

# プロジェクト名と使用言語を指定
project(game LANGUAGES CXX)


# 実行ファイル(game.exe)を作成し、ソースファイルとリソースファイルを指定
add_executable(game WIN32
    src/main.cpp
    App/Resource.rc
)


# C++の標準バージョンをC++23に設定し、必須とする
set_property(TARGET game PROPERTY CXX_STANDARD 23)
set_property(TARGET game PROPERTY CXX_STANDARD_REQUIRED ON)
# 文字コードをUTF-8、警告レベルを4に設定
target_compile_options(game PRIVATE /utf-8 /W4)


# MSVCのランタイムライブラリを静的リンク(マルチスレッド)に設定
set_property(TARGET game PROPERTY MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")


# 環境変数SIV3D_0_6_16からSiv3Dのパスを取得し、CMake用に変換
set(SIV3D_ENV $ENV{SIV3D_0_6_16})
file(TO_CMAKE_PATH "${SIV3D_ENV}" SIV3D)
# パスの確認用メッセージ
message(STATUS "SIV3D = ${SIV3D}")
message(STATUS "SIV3D_ENV: ${SIV3D_ENV}")
# Siv3Dのインクルードディレクトリを指定
target_include_directories(game PRIVATE ${SIV3D}/include ${SIV3D}/include/ThirdParty)


# 必要なライブラリのディレクトリをリンクパスに追加
target_link_directories(game PRIVATE
    ${SIV3D}/lib/Windows
    ${SIV3D}/lib/Windows/boost
    ${SIV3D}/lib/Windows/curl
    ${SIV3D}/lib/Windows/freetype
    ${SIV3D}/lib/Windows/glew
    ${SIV3D}/lib/Windows/harfbuzz
    ${SIV3D}/lib/Windows/libgif
    ${SIV3D}/lib/Windows/libjpeg-turbo
    ${SIV3D}/lib/Windows/libogg
    ${SIV3D}/lib/Windows/libpng
    ${SIV3D}/lib/Windows/libtiff
    ${SIV3D}/lib/Windows/libvorbis
    ${SIV3D}/lib/Windows/libwebp
    ${SIV3D}/lib/Windows/Oniguruma
    ${SIV3D}/lib/Windows/opencv
    ${SIV3D}/lib/Windows/opus
    ${SIV3D}/lib/Windows/zlib
)


# 必要なライブラリ・システムライブラリをリンク
target_link_libraries(game PRIVATE
    Siv3D$<$<CONFIG:Debug>:_d>.lib           # Siv3D本体
    libboost_filesystem-vc143-mt-s$<$<CONFIG:Debug>:gd>-x64-1_83.lib
    libcurl$<$<CONFIG:Debug>:-d>.lib
    freetype$<$<CONFIG:Debug>:d>.lib
    glew32s$<$<CONFIG:Debug>:d>.lib
    harfbuzz$<$<CONFIG:Debug>:_d>.lib
    libgif$<$<CONFIG:Debug>:_d>.lib
    turbojpeg-static$<$<CONFIG:Debug>:_d>.lib
    libogg$<$<CONFIG:Debug>:_d>.lib
    libpng16$<$<CONFIG:Debug>:_d>.lib
    tiff$<$<CONFIG:Debug>:d>.lib
    libvorbisfile_static$<$<CONFIG:Debug>:_d>.lib
    libvorbis_static$<$<CONFIG:Debug>:_d>.lib
    libwebp$<$<CONFIG:Debug>:_debug>.lib
    Oniguruma$<$<CONFIG:Debug>:_d>.lib
    opencv_core451$<$<CONFIG:Debug>:d>.lib
    opencv_imgcodecs451$<$<CONFIG:Debug>:d>.lib
    opencv_imgproc451$<$<CONFIG:Debug>:d>.lib
    opencv_objdetect451$<$<CONFIG:Debug>:d>.lib
    opencv_photo451$<$<CONFIG:Debug>:d>.lib
    opencv_videoio451$<$<CONFIG:Debug>:d>.lib
    opus$<$<CONFIG:Debug>:_d>.lib
    opusfile$<$<CONFIG:Debug>:_d>.lib
    zlib$<$<CONFIG:Debug>:d>.lib
    advapi32      # 以下はWindowsのシステムライブラリ
    crypt32
    dwmapi
    gdi32
    imm32
    ole32
    oleaut32
    opengl32
    shell32
    shlwapi
    user32
    winmm
    ws2_32
)


# Appフォルダ内のアセットをビルド後に実行ファイルのディレクトリへコピー
set(ASSET_DIR ${PROJECT_SOURCE_DIR}/App)
add_custom_command(
    TARGET game POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            "${ASSET_DIR}/"
            "$<TARGET_FILE_DIR:game>/"
    COMMENT "アセットを実行フォルダにコピーしています..."
)
