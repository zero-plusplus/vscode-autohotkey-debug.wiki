
![perftips](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/perftips.gif)

**Note if you have an extension installed that displays information inline, such as `eamodio.gitlens`, it may be overwritten by that information. Currently, you need to give up one or the other. But [[Meta variable]] are also supported by the [[Watch expression]], so you can use that instead.**

Available when `usePerfTips` is setting. See [[here|Launch-mode]] for details.

As with [Visual Studio's PerfTips](https://docs.microsoft.com/en-us/visualstudio/profiling/perftips?view=vs-2019), when debugging is break, the current line displays the execute time.

**Please note that the execute time displayed are not exact. See `{elapsedTime_s}` in [[Meta variable]] for details**