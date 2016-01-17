Table of Contents
=================
  * [Common things](#common-things)
  * [Naming conventions](#naming-conventions)
  * [Header guards](#header-guards)
  * [End of file](#end-of-file)
  * [Conditional compilation and preprocessor directives](#conditional-compilation-and-preprocessor-directives)
  * [File naming and mandatory content](#file-naming-and-mandatory-content)

### Common things
Shift width (indentation) is 4 spaces.

Line size is 120 columns.

Indentation is always one shift-width (4):

BAD
```cpp
    GatherInfo(expression, description, arg0, arg1, file, line,
               function, assertionInfo);
```
 GOOD
```cpp
    GatherInfo(expression, description, arg0, arg1, file, line,
        function, assertionInfo);
```
Open and close brackets of a section should be on the same level:

 BAD
```cpp
    if (lastErr==ERROR_SUCCESS) {
        *buffer = 0;
        return;
    }
```
 GOOD
```cpp
    if (lastErr==ERROR_SUCCESS)
    {
        *buffer = 0;
        return;
    }
```
Access modifiers are indented like goto labels - at the class level
indentation:

 BAD
```cpp
    class ObjectComparer
    {
    public:
        ObjectComparer();
        int Compare(const Object &a, const Object &b);
        private: int InternalCompare(const Object &a, const Object &b);
    };
```
 GOOD
```cpp
    class ObjectComparer
    {
    public:
        ObjectComparer();
        int Compare(const Object &a, const Object &b);
    private:
        int InternalCompare(const Object &a, const Object &b);
    };
```
Namespace content should not be indented:

 BAD:
```cpp
    namespace XRay
    {
        namespace Math
        {
            #define PI 3.14159265359
        }
    }
```
 GOOD
```cpp
    namespace XRay
    {
    namespace Math
    {
    #define PI 3.14159265359
    }
    }
```
When breaking up a long line, it should continue with one shift-width for
indentation:

 BAD
```cpp
    if (lineLength>1 && (screenSize.Vertical<bufferSize.Vertical
                          || explicitLines))
    {
        printf("this is a test section that will show how to handle "
               "long lines, such as %s which is %d lines long",
               "this", 2);
        SetWindowText( hWnd,
                       "Button Name" );
    }
```
 GOOD
```cpp
    if (lineLength>1 && (screenSize.Vertical<bufferSize.Vertical
        || explicitLines))
    {
        printf("this is a test section that will show how to handle "
            "long lines, such as %s which is %d lines long", "this", 2);
        SetWindowText(hWnd, "Button Name");
    }
```
if/for/while statement that takes more than one line should always have
brackets same thing goes when the then/loop part is more than one line:

 BAD
```cpp
    if (!ErrorAfterDialog)
        MessageBox(NULL, "Fatal error occured\n\n"
            "Press OK to abort program execution", "Fatal error",
            MB_OK|MB_ICONERROR|MB_SYSTEMMODAL);
```
 GOOD
```cpp
    if (!ErrorAfterDialog)
    {
        MessageBox(NULL, "Fatal error occured\n\n"
            "Press OK to abort program execution", "Fatal error",
            MB_OK|MB_ICONERROR|MB_SYSTEMMODAL);
    }
```
Function prototypes should be spaced like function calls:

 BAD
```cpp
    void Debug::Backend(const char *reason,
                        const char *expression,
                        const char *arg0,
                        const char *arg1,
                        const char *file,
                        int line,
                        const char *function,
                        bool &ignoreAlways);
    {
        // function code
    }
```
 BAD
```cpp
    void Debug::Backend(const char *reason, const char *expression, const
        char *arg0, const char *arg1, const char *file, int line, const char *
        function, bool &ignoreAlways);
```
 GOOD
```cpp
    // declaration
    static void Backend(const char *reason, const char *expression,
        const char *arg0, const char *arg1, const char *file, int line,
        const char *function, bool &ignoreAlways);

    // implementation
    void Debug::Backend(const char *reason, const char *expression,
        const char *arg0, const char *arg1, const char *file, int line,
        const char *function, bool &ignoreAlways)
    {
        // function code
    }

    // if you need to comment parameters
    void Debug::Backend(
        const char *reason, // error reason
        const char *expression, // failed expression
        const char *arg0, // first argument
        const char *arg1, // second argument
        const char *file,
        int line,
        const char *function,
        bool &ignoreAlways) // ignore errors of this type
    {
        // function code
    }
```
switch statements should have the case on the same level, no space before ':'.

if the case is one line, then one space after ':':

 BAD
```cpp
    switch (vendor)
    {
        case Vendor::Intel :
            ...
        case Vendor::AMD :
            ...
    }
```
 GOOD
```cpp
    switch (vendor)
    {
    case Vendor::Intel:
        ...
    case Vendor::AMD:
        ...
    }
```
 GOOD
```cpp
    switch (controlId)
    {
    case IDC_TOGGLESTATS:
        app->drawStats = !app->drawStats;
        break;
    case IDC_RESETCAMERA:
        app->ResetCamera();
        break;
    case IDC_LIGHT_SIZE:
    {
        auto r = hud->GetSlider(IDC_LIGHT_SIZE)->GetValue()*0.01f;
        app->spotLightObj->SetLightRadius(r);
        break;
    }
    }
```
 GOOD
```cpp
    switch (vendorId)
    {
    case 0x756e6547: vendor = Vendor::Intel; break;
    case 0x68747541: vendor = Vendor::AMD; break;
    default: vendor = Vendor::Unknown; break;
    }
```
No space between function name and opening brackets,
no space between opening brackets and first parameter,
one space after comma:

 BAD
```cpp
    Msg ("hello %s\n", "world");
    Msg( "hello world\n" );
    Msg("hello world\n","world");
```
 GOOD
```cpp
    Msg("hello world\n", "world");
```
One space after reserved words before the opening parenthesis:

 BAD
```cpp
    if(OnDialog)
```
 GOOD
```cpp
    if (OnDialog)
```
'then' part of if statement should be in a separate line.
Reason: allows to debug the if and see when it is run.

 BAD
```cpp
    if (OnDialog) OnDialog(true);
```
 GOOD
```cpp
    if (OnDialog)
        OnDialog(true);
```
else if statements should be on the same level at the starting if

Reason: this is similar to switch statement.

 BAD
```cpp
    if (!strcmp(argv[1],"--help")) PrintUsage();
    else if (!strcmp(argv[1], "--run")) {
        RunApplication();
        PrintResults();
    } else PrintError();
```
 GOOD:
```cpp
    if (!strcmp(argv[1], "--help"))
        PrintUsage();
    else if (!strcmp(argv[1], "--run"))
    {
        RunApplication();
        PrintResults();
    }
    else
        PrintError();
```
return statements should not have parentheses and should not have a space
after them:

 BAD
```cpp
    return (0);
```
 GOOD
```cpp
    return 0;
```
 BAD
```cpp
    return ;
```
 GOOD
```cpp
    return;
```
Don't use unneeded parentheses in expressions:

 BAD
```cpp
    if ((a!=b) || (c!=d))
        ...
```
 GOOD
```cpp
    if (a!=b || c!=d)
        ...
```
Don't call return at the end of a function returning void:

 BAD
```cpp
    void foo()
    {
        bar();
        return;
    }
```
 GOOD
```cpp
    void foo()
    {
        bar();
    }
```
Don't separate code sections with more than one blank line.

class/struct/enum definitions, initializations should open { at the next line:

 BAD
```cpp
    struct Size {
        int Width;
        int Height;
    };
```
 GOOD
```cpp
    struct Size
    {
        int Width;
        int Height;
    };
```
 GOOD (no members)
```cpp
    struct Dummy {};
```
 BAD
```cpp
    Size size = {
        LayoutHelper::AdjustLength(Clamp(length, 0, 1024)),
        LayoutHelper::CalculatePreferredHeight(length, scaleFactor.y)
    };
```
 GOOD
```cpp
    Size size =
    {
        LayoutHelper::AdjustLength(Clamp(length, 0, 1024)),
        LayoutHelper::CalculatePreferredHeight(length, scaleFactor.y)
    };
```
 GOOD (initialization fits in a single line)
```cpp
    Size size = {1024, 16};
```
Prefer C++ comments to C comments:

 GOOD
```cpp
    /* draw overlay statistics */
    DrawStats();
```
 GOOD (better)
```cpp
    // draw overlay statistics
    DrawStats();
```
Comments should be aligned as the code they comment, or one space after
the end of line:

 BAD
```cpp
    /*
     * draw overlay statistics
     */
    DrawStats();
```
 BAD
```cpp
    //
    // draw overlay statistics
    //
    DrawStats();
```
 GOOD
```cpp
    /* draw overlay statistics */
    DrawStats();
```
 GOOD (better)
```cpp
    // draw overlay statistics
    DrawStats();
```
 GOOD
```cpp
    DrawStats(); // draw overlay statistics
```
Comments which occupy more than one line should adhere to the following
guidline:

 BAD
```cpp
    //
    // last render stage: draw overlay engine performance statistics
    // (input, render, sound, ai, physics)
    //
    DrawStats();
```
 GOOD
```cpp
    // last render stage: draw overlay engine performance statistics
    // (input, render, sound, ai, physics)
    DrawStats();
```
Common sense should come into play when deciding whether to use for or while
loops:

 BAD
```cpp
    int i = 0;
    while (i<10)
    {
         i++;
         ...
    }
```
 GOOD
```cpp
    for (int i = 0; i<10; i++)
        ...
```
 BAD
```cpp
    for (ptr = ptr->next; ptr; ptr = ptr->next)
        ...
```
 GOOD
```cpp
    while (ptr = ptr->next, ptr)
       ...
```
In for and while loops without a statement, statement separator should be in
the same line.

 BAD
```cpp
   for(i = 0; Test(i); i++)
       ;
```
 GOOD
```cpp
   for (i = 0; Test(i); i++);
```
Put one space before and after an assignment operator:

 BAD
```cpp
    int a=0;
    x= x+1;
    capacity*=2;
```
 GOOD
```cpp
    int a = 0;
    x = x+1;
    capacity *= 2;
```
Don't put a space before a statement separator, put one after it:

 BAD
```cpp
    for (i = 0 ;i<10 ;i--, j *= 2) ;
```
 GOOD
```cpp
    for (i = 0; i<10; i--, j *= 2);
```
Don't put a space after increment and decrement. Increment after the value,
not before.

 BAD
```cpp
    i --;
    ++j;
```
 GOOD
```cpp
    i--;
    j++;
```
Trivial > >= < <= == != expressions should not have spaces around them.

Examples: `a, array[i].var[j], sizeof(Foo), x+1`

Pointers (`->`) are not counted as trivial expressions for `> >= < <=`, since it's
hard to read `x->y>z`, while its easy to read `x->y==z`.

 BAD
```cpp
    if (x > 5)
```
 GOOD
```cpp
    if (x>5)
```
 BAD
```cpp
    if (x+1>5)
```
 GOOD
```cpp
    if (x+1 > 5)
```
 BAD
```cpp
    if (f(x, y) > g(y, z))
```
 GOOD
```cpp
    if (f(x, y)>g(y, z))
```
 BAD
```cpp
    if (x->y == 5)
```
 GOOD
```cpp
    if (x->y==5)
```
 BAD
```cpp
    if (x->y>=5)
```
 GOOD
```cpp
    if (x->y >= 5)
```
Don't increment, set or change value of variable inside a function call:

 BAD
```cpp
    CalcXY(i++, 2);
```
 BAD
```cpp
    SetX(i = 3);
```
 GOOD (if i is not a global)
```cpp
    CalcXY(i, 2);
    i++;
```
 GOOD (if i is a global that CalcXY() uses)
```cpp
    i++;
    CalcXY(i-1, 2);
```
 GOOD
```cpp
    if (i++)
        a[i++] = 4;
```
 GOOD (if i is not a global)
```cpp
    i = 3;
    SetX(i);
```
In for loops, when there is a function that gets the next element, it should
be done once (inside the step condition):

 BAD:
```cpp
    for (int i = 0, ch = GetChar(); ch=='\r'; ch = GetChar(), i++)
        HandleResult(ch);
```
 GOOD:
```cpp
    for (int i = 0; (ch = GetChar())=='\r'; i++)
        HandleResult(ch);
```
When assigning in a truth value (if/for/while), use the following pattern in
order to eliminate compiler warnings:

 BAD:
```cpp
    for (int i = 0; ch = GetChar(); i++)
        HandleResult(ch);
    if (x = ComputeNum())
        return x;
```
 GOOD:
```cpp
    for (int i = 0; ch = GetChar(), ch; i++)
        HandleResult(ch);
    if (x = ComputeNum(), x)
        return x;
```
In string initialization and null termination, you must use 0:

 BAD:
```cpp
    string[0] = '\0';
    if (string[3]=='\0')
    {
    }
```
 GOOD:
```cpp
    *string = 0;
    if (!string[3])
    {
    }
```
### Naming conventions
Naming conventions:
- Do choose easily readable identifier names. For example, a variable named
  `horizontalAlignment` is more readable in English than `alignmentHorizontal`.
- Do not use Hungarian notation except in the following cases:
  - UI-related code, i.e. `btnOpen`, `lblMessage`, `chkRecursive`, `cbGameType`
  - Interface classes: `IClient`, `IGameLevel`, `IGamePersistent`, etc
  - Template type arguments: `TBase`, `TResult`

Casing styles:
- class/struct/enum: `PascalCase`
  - Math primitives can be in lowercase:
    `vector2f`, `angle3f`, `matrix44f`
  - Using declarations of primitive types can be in `lowercase`:
    `uint`, `int16`, `uint64`
- Functions: `PascalCase`
- Public and protected fields: `PascalCase`
  - Math primitives can use `lowercase`:
    `vector2f.x`, `angle3f.yaw`, `matrix44f.m03`
- Private fields: `camelCase`
- Local variables: `camelCase`
- Global variables: `PascalCase`
- Namespaces: `PascalCase`

Don't put inline qualifier on a function defined within a class definition -
such function is inline according to the standard.

When defining an interface class, declare destructor as pure virtual and add
its empty inline implementation after the class definition:

 GOOD
```cpp
    class IServer
    {
    public:
        virtual ~IServer() = 0;
    };
    
    inline IServer::~IServer() {}
```
Do not mark interface classes with linkage attributes.

When overriding virtual function, use override specifier on function
declaration.

 BAD
```cpp
    class Server : public IServer
    {
        ...
        virtual void OnClientConnected(IClient *client);
        ...
    };
```
 GOOD
```cpp
    class Server : public IServer
    {
        ...
        virtual void OnClientConnected(IClient *client) override;
        ...
    };
```
Checking function return values:
Functions that return bool or a pointer will be checked without
comparing, if they return true or false.

 BAD
```cpp
    if (strstr(args, " -h")!=nullptr)
        PrintHelp();
```
 GOOD
```cpp
    if (strstr(args, " -h"))
        PrintHelp();
```
 BAD
```cpp
    if (IsUpdateRequired()==true)
        Update();
```
 GOOD
```cpp
    if (IsUpdateRequired())
        Update();
```
 BAD
```cpp
    cl = GetClient(id);
    if (cl==nullptr)
        return nullptr;
```
 GOOD
```cpp
    cl = GetClient(id);
    if (!cl)
        return nullptr;
```
 BAD
```cpp
    cl = GetClient(id);
    if (cl!=nullptr)
        Disconnect(cl);
```
 GOOD
```cpp
    cl = GetClient(id);
    if (cl)
        Disconnect(cl);
```
When allocating a structure on stack, use zero initializer unstead of memset:

 BAD
```cpp
    ShaderParams params;
    memset(&params, sizeof(params), 0);
```
 GOOD
```cpp
    ShaderParams params = {};
```
When possible, prefer inline functions to macros:

 BAD
```cpp
    #define RAD2DEG(angle) ((angle)*180/PI)
```
 GOOD
```cpp
    template <typename T>
    T RadiansToDegrees(T angle) { return angle*180/PI; }
```
Macro names should normally be all upper case, with normal spacing as rest of
code:

 BAD
```cpp
    #define RAD2DEG( angle ) ((angle)*180/PI)
    #define RAD2DEG(angle) \
        ((angle) * 180 / PI)
```
 GOOD
```cpp
    #define RAD2DEG(angle) ((angle)*180/PI)
```
 GOOD
```cpp
    #define RAD2DEG(angle) \
        ((angle)*180/PI)
```
Common use macros that are more than one statement long should be encapsulated
by do...while(false). This enables using them inside if...else statements:

Example usage:
```cpp
    if (condition)
        DO_A_AND_B;
    else
        DoSomethingElse();
```
 BAD
```cpp
    #define DO_THIS_AND_THAT() \
    { \
        DoThis(); \
        DoThat(); \
    }
```
 GOOD
```cpp
    #define DO_THIS_AND_THAT() \
    do { \
        DoThis(); \
        DoThat(); \
    } while (false)
```
Don't use forward declarations unless they are necessary. Instead, change the
order so the caller is below the callee.

 BAD
```cpp
    void Callee();
    void Caller()
    {
        Callee();
    }
    void Callee()
    {
    }
```
 GOOD
```cpp
    void Callee()
    {
    }
    void Caller()
    {
        Callee();
    }
```
Prefer portable data types from Common.hpp over OS specific data types:

 BAD
```cpp
    BYTE b;
    DWORD w;
```
 GOOD
```cpp
    byte b;
    uint32 w;
```
### Header guards

At the beginning of a file add inclusion protection. Don't use include guards.
Instead, use #pragma once - it's less prone to making mistakes and it is less
code to type. Though it's not a part of the standard, it's well supported
across compilers.

 BAD
```cpp
    #ifndef _XRAY_HPP_
    #define _XRAY_HPP_
    
    // The XRay.hpp content comes here
    
    #endif // _XRAY_HPP_
```
 GOOD
```cpp
    #pragma once

    // The XRay.hpp content comes here
```
### End of file

Files should terminate with an empty line:

 BAD
```cpp
    int main()
    {
        return 0;
    }<EOF>
```
 GOOD
```cpp
    int main()
    {
        return 0;
    }
    <EOF>
```
### Conditional compilation and preprocessor directives

COMPLEX #if sections should adhere to the following guideline:

 BAD
```cpp
    #ifndef NO_SINGLE
        Msg("* Found new patch: %s", versionName);
        #ifdef DOWNLOAD_UPDATES
            #ifdef DOWNLOAD_UPDATES_GATHER_STATS
        DownloadStats stats;
        DownloadUpdate(downloadUrl, stats);
        stats.Dump();
            #else
        DownloadUpdate(downloadUrl);
            #endif
        #endif
    #endif
```
 BAD
```cpp
    #ifndef NO_SINGLE
        Msg("* Found new patch: %s", versionName);
    # ifdef DOWNLOAD_UPDATES
    #  ifdef DOWNLOAD_UPDATES_GATHER_STATS
        DownloadStats stats;
        DownloadUpdate(downloadUrl, stats);
        stats.Dump();
    #  else
        DownloadUpdate(downloadUrl);
    #  endif
    # endif
    #endif
```
 GOOD
```cpp
    #ifndef NO_SINGLE
        Msg("* Found new patch: %s", versionName);
    #ifdef DOWNLOAD_UPDATES
    #ifdef DOWNLOAD_UPDATES_GATHER_STATS
        DownloadStats stats;
        DownloadUpdate(downloadUrl, stats);
        stats.Dump();
    #else
        DownloadUpdate(downloadUrl);
    #endif
    #endif
    #endif
```
SIMPLE #if sections should not be indented:

 GOOD
```cpp
    #ifndef DEBUG
    #ifdef _DEBUG
    #define DEBUG
    #endif
    #ifdef MIXED
    #define DEBUG
    #endif
    #endif
```
 BAD
```cpp
    #ifndef DEBUG
        #ifdef _DEBUG
            #define DEBUG
        #endif
        #ifdef MIXED
            #define DEBUG
        #endif
    #endif
```
 GOOD
```cpp
    void Sleep(int milliseconds)
    {
    #ifdef WINDOWS
        ::Sleep(milliseconds);
    #else
        ::sleep(milliseconds);
    #endif
    }
```
 BAD
```cpp
    void Sleep(int milliseconds)
    {
        #ifdef WINDOWS
            ::Sleep(milliseconds);
        #else
            ::sleep(milliseconds);
        #endif
    }
```
After #endif you can put a comment telling to what if it belongs if there is
a large gap between the #if and its corresponding #endif.

 BAD
```cpp
    #ifdef _EDITOR
        VerifyPath(path);
    #endif // _EDITOR
```
 GOOD
```cpp
    #ifdef _EDITOR
        VerifyPath(path);
    #endif
```
 GOOD
```cpp
    #ifdef _EDITOR
        // Lots of editor related code, that you really have to scroll down
        // to see all of it.
    #endif // _EDITOR
```
Only use the defined() macro when you have a complex expression. If you find
that you do need to use the defined() macro for more than one flag, see if
that flags can be grouped under another one new flag:

 BAD
```cpp
    #ifndef DEDICATED_SERVER
    #ifdef CONFIG_SHOW_LOGO_WINDOW
        DestroyWindow(logoWindow);
    #endif
    #endif
```
 BAD
```cpp
    #if defined(CONFIG_SHOW_LOGO_WINDOW)
        DestroyWindow(logoWindow);
    #endif
```
 GOOD
```cpp
    #ifdef CONFIG_SHOW_LOGO_WINDOW
        DestroyWindow(logoWindow);
    #endif
```
 GOOD (since you really need both flags)
```cpp
    #if !defined(DEDICATED_SERVER) && defined(CONFIG_SHOW_LOGO_WINDOW)
        DestroyWindow(logoWindow);
    #endif
```
Use `using` instead of `typedef`:

 BAD
```cpp
    typedef void (*FunctionType)(double);
    typedef Vector3<float> vector3f;
```
 GOOD
```cpp
    using FunctionType = void (*)(double);
    using vector3f = Vector3<float>;
```
Use strongly typed enums instead of plain C enums:

 BAD
```cpp
    enum CmdStatus
    {
        CmdStatusOk,
        CmdStatusInProgress,
        CmdStatusFailed,
    };
```
 GOOD
```cpp
    enum class CmdStatus
    {
        Ok,
        InProgress,
        Failed,
    };
```
Enums that can be serialized should have values assigned:

 BAD
```cpp
    enum class CmdStatus
    {
        Ok = 1,
        InProgress,
        Failed,
    };
```
 GOOD
```cpp
    enum class CmdStatus
    {
        Ok = 1,
        InProgress = 2,
        Failed = 3,
    };
```
Every enum line have to be comma terminated - this makes the enum extensible.
Only separate the last line, if it is meant to never be surpassed.

 BAD
```cpp
    enum class CmdType
    {
        Reset = 1,
        Load = 2,
        Save = 3
    };
```
 GOOD
```cpp
    enum class CmdType
    {
        Reset = 1,
        Load = 2,
        Save = 3,
    };
```
 GOOD
```cpp
    enum class CmdType
    {
        Reset = 1,
        Load = 2,
        Save = 3,
        Invalid = 0xFF
    };
```
Put the pointer and reference next to the identifier:

 BAD
```cpp
    IClient* GetServerClient();
    void BanAddress(const IPAddress& ip);
```
 GOOD
```cpp
    IClient *GetServerClient();
    void BanAddress(const IPAddress &ip);
```
Put static/const/volatile/mutable before the type:

 BAD
```cpp
    int const static z;
    bool volatile exit;
    int static Log(char const *s);
    bool mutable lastState;
    char const* const* name;
```
 GOOD
```cpp
    static const int z;
    volatile bool exit;
    static int Log(char const *s);
    mutable bool lastState;
    const char *const *name;
```
Use stack allocation for local variables of constant size. Use dynamic
allocation only when needed.

 BAD
```cpp
    ConnectionParams *cp = new ConnectionParams();
    ...
    delete cp;
```
 GOOD
```cpp
    ConnectionParams cp;
```
Operator delete also handles nullptr, so no need for 'if ()' before it:

 BAD (if str can be null):
```cpp
    if (str)
        delete str;
```
 GOOD:
```cpp
    delete str;
```
Constant strings longer than one line should be closed on each line by a quote
and opened again on the next line. Words should have the space after them on
the same line.

 BAD
```cpp
    Log("Hello world, this is a long string that we want to print and 
is more than 120 chars long so we need to split it");
```
 BAD
```cpp
    Log("Hello world, this is a long string that we want to print"
        " and is more than 120 chars long so we need to split it");
```
 GOOD
```cpp
    Log("Hello world, this is a long string that we want to print "
        "and is more than 120 chars long so we need to split it");
```
Functions that accept zero parameters should be defined without void:

 BAD
```cpp
    IClient *GetServerClient(void);
```
 GOOD
```cpp
    IClient *GetServerClient();
```
Trivial + - * / expressions should not have spaces around them:

 BAD
```cpp
    Foo(a + b);
```
 GOOD
```cpp
    Foo(a+b);
```
 BAD
```cpp
    Foo(2 * (a + b));
```
 GOOD
```cpp
    Foo(2*(a+b));
```
 BAD
```cpp
    Foo((a + b) / (1000 * 1000));
```
 GOOD
```cpp
    Foo((a+b)/(1000*1000));
```
 BAD
```cpp
    Foo((Min(aMin, bMin)+Max(aMax, bMax))*(width+Pow(a, p))/(1000*1000));
```
 GOOD
```cpp
    Foo((Min(aMin, bMin)+Max(aMax, bMax)) * (width+Pow(a, p)) / (1000*1000));
```
Don't put empty lines between code inside functions. If you want to separate
code fragments, put a comment line.

 BAD
```cpp
    for (auto &item : items)
        storage.push_back(item);
    
    if (!storage.size())
        Log("! ERROR: No items found");
```
 GOOD
```cpp
    for (auto &item : items)
        storage.push_back(item);
    // check if there's no items
    if (!storage.size())
        Log("! ERROR: No items found");
```
### File naming and mandatory content

Class `Foo` in `src/Bar/Foo.cpp` & `Foo.hpp`.

All files should follow this exact example.

Unless using precompiled headers, `#include "Config.hpp"` must be first in
the `*.cpp` file to make sure the features configuration affect all the rest of
the files. If using precompiled headers, `#include "Config.hpp"` must appear
immediately after the precompiled header file (e.g. `stdafx.hpp`).

Header files must be self contained, i.e. they must be able to compile
without relying on another include line to come before them.

Therefore `#include "Foo.hpp"` must be immediately after to make sure Foo.hpp
compiles standalone without any dependency on includes before it.

 GOOD

 Foo.hpp template
```cpp
    #pragma once
    #include "Config.hpp"
    // ... Put here minimal includes required by Foo.hpp ...
    
    // ... Put here your declarations ...
```
 Foo.cpp template
```cpp
    #include "Config.hpp"
    #include "Foo.hpp"
    // ... Put here minimal includes required by Foo.cpp ...
    
    // ... Put here your code ...
```
 GOOD (using precompiled headers)

 stdafx.hpp template
```cpp
    #pragma once
    #include "Config.hpp"
    // ... Put here additional includes ...
```    
 Foo.hpp template
```cpp
    #pragma once
    #include "Config.hpp"
    // ... Put here minimal includes required by Foo.hpp ...
    
    // ... Put here your declarations ...
```
 Foo.cpp template
```cpp
    #include "stdafx.hpp"
    #include "Config.hpp"
    #include "Foo.hpp"
    // ... Put here minimal includes required by Foo.cpp ...
    
    // ... Put here your code ...
```

Use `#include "Foo.hpp"` for headers in the same directory as the source
including them.

Use `#include "PathToFoo/Foo.hpp"` for headers in other directories, where
PathToFoo is relative to root engine directory.

Use `#include <Foo.hpp>` for external system files.

 BAD
```cpp
    #include <Config.hpp>
    #include <xrCore/xrCore.hpp>
    #include "IReader.hpp"
    #include "algorithm"
```
 GOOD
```cpp
    #include "Config.hpp"
    #include "xrCore.hpp" // we are in src/xrCore directory
    #include "IO/IReader.hpp" // from src/xrCore/IO/IReader.hpp
    #include <algorithm>
```
Free function used in one CPP file: should be implemented static, and a declaration in the CPP file should only be added if used before implementation.

Free function used out of the CPP file (global): should be declared in the HPP file.
class/struct used in one CPP file: should be declared inside the CPP file.

A pointer is needed out of the CPP file: a forward declaration should be in the HPP file, and the definition should be in the C file.

class/struct members are needed out of the CPP file: declare it in the HPP file.

Comments of `XXX` should be `<keywords>: <comment>`. Multiple names should be
separated with a '/':

 BAD

    XXX: dima: optimize this case
    XXX alexmx: RENDER check if already loaded
    XXX alexmx: oles: move to common

 GOOD

    XXX: optimize this case
    XXX dima: optimize this case
    XXX alexmx RENDER: check if already loaded
    XXX alexmx/oles: move to common
