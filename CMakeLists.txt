
set(source_files
    imgui.cpp
    imgui.h
    imgui_demo.cpp
    imgui_draw.cpp
    imgui_internal.h
    imgui_widgets.cpp
    imstb_rectpack.h
    imstb_textedit.h
    imstb_truetype.h
	imgui_tables.cpp
	backends/imgui_impl_opengl3.h
	backends/imgui_impl_opengl3.cpp
	backends/imgui_impl_win32.h
	backends/imgui_impl_win32.cpp
	backends/imgui_impl_dx12.h
	backends/imgui_impl_dx12.cpp	
)

add_library(imgui STATIC ${source_files})

target_include_directories(imgui PUBLIC "${CMAKE_CURRENT_LIST_DIR}")