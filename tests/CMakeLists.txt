include(FetchContent)
FetchContent_Declare(
    doctest
    GIT_REPOSITORY https://github.com/doctest/doctest.git
)
FetchContent_MakeAvailable(doctest)

add_executable(SwissMapTests main.cpp)
target_link_libraries(SwissMapTests PRIVATE doctest SwissMap)