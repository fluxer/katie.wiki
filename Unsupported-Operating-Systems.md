Support for several proprietary and discontinued Operating Systems has been removed. This was done in https://github.com/fluxer/katie/commit/f38dd689dab9083e10fd2398cf81278afcd012bb, https://github.com/fluxer/katie/commit/1aeb5c27a6811025168cec255de5be3d1098cbed and https://github.com/fluxer/katie/commit/ebe43fe053bf8713137ea7c4c04e08638f330129. You can check for the internal and toolkit definitions in your projects and decide if you want to support them. Here is a table of them:

 Internal                                       | Toolkit
------------------------------------------------|------------------------------------------------
 `hpux` or `__hpux`                             | `Q_OS_HPUX`
 `__native_client__`                            | `Q_OS_NACL`
 `__bsdi__`                                     | `Q_OS_BSDI`
 `__osf__`                                      | `Q_OS_OSF`
 `_AIX`                                         | `Q_OS_AIX`
 `__Lynx__`                                     | `Q_OS_LYNX`
 `__DGUX__`                                     | `Q_OS_DGUX`
 `_SEQUENT_`                                    | `Q_OS_DYNIX`
 `_SCO_DS`                                      | `Q_OS_SCO`
 `__USLC__`                                     | `Q_OS_UNIXWARE`
 `__svr4__`                                     | `Q_OS_UNIXWARE`
 `__ultrix` or `ultrix`                         | `Q_OS_ULTRIX`
 `sinix`                                        | `Q_OS_RELIANT`
 `__APPLE__`                                    | `Q_OS_DARWIN` and `Q_OS_DARWIN32`
 `__LP64__`                                     | `Q_OS_DARWIN64`
 `__CYGWIN__`                                   | `Q_OS_CYGWIN`
 `MSDOS` or `_MSDOS`                            | `Q_OS_MSDOS`
 `__OS2__`                                      | `Q_OS_OS2`
 `__EMX__`                                      | `Q_OS_OS2EMX`
 `WIN64` or `_WIN64` or `__WIN64__`             | `Q_OS_WIN32` and `Q_OS_WIN64`
 `WIN32` or `_WIN32` or `__WIN32__` or `__NT__` | `Q_OS_WIN32`
 `WINCE` or `_WIN32_WCE`                        | `Q_OS_WINCE`
 `__MWERKS__` and `__INTEL__`                   | `Q_OS_WIN32`
 `__QNXNTO__`                                   | `Q_OS_QNX`
 `__INTEGRITY`                                  | `Q_OS_INTEGRITY`
 `VXWORKS`                                      | `Q_OS_VXWORKS`