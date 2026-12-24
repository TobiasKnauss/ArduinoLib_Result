# Arduino Library "Result"

## Source
This library is available at [Github repository][Github_Result] and [PlatformIO registry][PlatformIO_Result].

## Description
Result is a C++ library for Arduino that provides a single static class of the same name and an enum `EResult`.

The enum values of `EResult` are used as return values of functions, indicating either `SUCCESS` or a failure code.

The function `GetText (EResult i_Result)` of that class returns the name of the given enum value. This is used to show the meaningful failure name instead of a meaningless numeric value in debug prints.

## Usage
The class has no constructor; all methods are `static`.

Example of a function with `EResult` return type:
```c++
::EResult DemoClass::DemoMethod (uint16_t i_Arg1)
{
  if (i_Arg1 < 10)
    return ::EResult::FAIL_Value_BelowLimit;  // "global" EResult failure code

  if (bufferLength < c_MessageMinLength)
    return ::EResult::FAIL_Buffer_TooSmall;  // "global" EResult failure code

  if (!isMessageFound)
    return (::EResult)EResult::FAIL_Message_NotFound;  // "local" EResult failure code: Another EResult enum is defined inside DemoClass

  return ::EResult::SUCCESS;  // "global" EResult return code (no failure)
}
```

Example for calling such a function:
```c++
::EResult result = DemoMethod (123);
if (result != ::EResult::SUCCESS)
  return result;  // else: continue execution of the current method. A debug print may be done here or at the top level.

Serial.println (Result::GetText (result));
Serial << F("DemoMethod() result=") << DemoMethod::GetResultText (result) << endl;
// DemoMethod::GetResultText() is a similar method that prints the result name if it is a local EResult; otherwise, it calls Result::GetText().
```

## Dependencies
- Arduino

## Notices

### Updates

The github repsitory (link above) may contain newer versions of the library and/or enhancements and corrections in the README.\
Code changes will be published in the PlatformIO registry soon after, but other types of changes may appear delayed because creating a new version number --which is requires for every publication-- is pointless if only the README or other non-code-related files are changed.



[Github_Result]: https://github.com/TobiasKnauss/ArduinoLib_Result
[PlatformIO_Result]: https://registry.piolabs.com/libraries/tobiasknauss/Result
