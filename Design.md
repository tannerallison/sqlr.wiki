### Process
* List<IProcessStep> ProcessSteps
* Begin()
* Cancel()

Should there be a separate ProcessExecutor to handle the running of processes? If we don't want processes to be multi-threaded that would be the way to go. But if we want the ability to run multiple processes in parallel, maybe the process handles it's own running.