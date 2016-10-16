Welcome to the conveyer wiki!

Conveyer framework support processing modules using single 'RunnerInterface' interface. The processing is performed in chain witin special working thread under TheraPoolExecutor subclass. Main aim is to put maximum low level work to the framework.

Main features:
- [general inteface](https://github.com/asurkov-mailru/conveyer/wiki/RunnerInterface) simple general interface for invocation;
- [special class](https://github.com/asurkov-mailru/conveyer/wiki/Data-transport) for intermodule data transprot;
- [workflow changes](https://github.com/asurkov-mailru/conveyer/wiki/Workflow) (including backward jumps enabling iteration) and subroutine calls.
- [single XML configuration document](https://github.com/asurkov-mailru/conveyer/wiki/Configuration) with hierarhial congiguration element composition: every module (framework and application) settings (as XML element) is put within common document.

