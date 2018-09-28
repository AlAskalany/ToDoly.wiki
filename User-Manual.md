# User Manual

[1. Creating and Editing Tasks](#1-Creating-and-Editing-Tasks)

[2. Managing Tasks](#2-managing-tasks)

[3. Viewing Lists of Tasks](#3-viewing-lists-of-tasks)

[4. Saving Changes](#4-saving-changes)

## 1. Creating and Editing Tasks

#### Adding a Task

```console
todoly task add --task-title "Buy eggs" --task-project "Shopping" --task-duedate "2018-10-25"
```

#### Updating a Task

```console
todoly task update --task-title "Buy eggs" --task-project "Shopping" --task-duedate "2018-10-25"
```

#### Deleting a Task

```console
todoly task --task-delete
```

## 2. Managing Tasks

#### Assigning a Project to a Task

```console
todoly task --task-project "Shopping"
```

#### Assigning a Due Date to a Task

```console
todoly task --task-duedate "2018-10-25"
```

## 3. Viewing Lists of Tasks

#### Viewing Tasks by Project

```console
todoly --tasks-list project
```

#### Viewing Tasks by Due Date

```console
todoly --tasks-list duedate
```

## 4. Saving Changes

### Quitting and Saving

```console
todoly --quit-save
```
