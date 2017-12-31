VS2017로 하는 것이 더 좋긴 하겠지만 '일단'은 유료이기 때문에 무료로 제공하는 VSCODE에 확장 프로그램을 설치해서 C/C++ 공부를 하는 것이 좋다.
우선 가볍기도 하고..?

확장프로그램: C/C++, Code Runner

추가 커스텀 작성:
~~~
"code-runner.executorMap": {
    "cpp": "cd $dir && g++ $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt"
}
~~~