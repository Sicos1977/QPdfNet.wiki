If you want to build qpdf your self then get it first from [https://github.com/qpdf/qpdf](https://github.com/qpdf/qpdf)

https://qpdf.readthedocs.io/en/stable/

After that open the file `qpdfjob-c.cc` and add the method that is show below

```c++
int
qpdfjob_run_from_json_with_result(char const* json, char const** cout_result, char const** cerr_result)
{
    int result = 0;
    std::ostringstream cout;
    std::ostringstream cerr;
    QPDFJob j;
    j.setOutputStreams(&cout, &cerr);
    try {
        j.initializeFromJson(json);
        j.run();
        result = j.getExitCode();
    } catch (std::exception& e) {
        cerr << "qpdfjob json: " << e.what() << std::endl;
        result = QPDFJob::EXIT_ERROR;
    }
    *cout_result = QUtil::copy_string(cout.str());
    *cerr_result = QUtil::copy_string(cerr.str());
    return result;
}```

Also open the file `qpdfjob-c.h` and add this to it

```c++
/* A method that outputs out and err as a string instead of writing it
* to the console so that it can be captured and used from another
* language like C#
*/
QPDF_DLL
int qpdfjob_run_from_json_with_result(char const* json, char const** cout_result, char const** cerr_result);
```

After this compile qpdf in x64 release mode and after compiling get the file `qpdf29.dll`