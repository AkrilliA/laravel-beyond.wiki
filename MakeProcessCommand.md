## Usage
A process is an execution of actions specific to a user. For example, the process of editing a product can differ whether it is executed by an administrator or a simple user.

### Difference to an action
The main difference between a process and an action is that an action is something general, i.e. it does the same thing regardless of the user executing it, e.g. saving a product. The fact that the action only receives the data that the user is actually allowed to save/change is in turn the task of the process.

## Create a new process
```bash
php artisan beyond:make:process [Module.][Subfolder/]{Name}
```

### Examples
```bash
php artisan beyond:make:process User.Admin/CreateUserProcess // User/App/Processes/Admin/CreateUserProcess
php artisan beyond:make:process Admin/CreateUserProcess // {Module}/App/Processes/Admin/CreateUserProcess
php artisan beyond:make:process User.CreateUserProcess // User/App/Processes/CreateUserProcess
php artisan beyond:make:process CreateUserProcess // {Module}/App/Processes/CreateUserProcess
```
