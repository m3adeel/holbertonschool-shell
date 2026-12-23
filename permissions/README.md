# Permissions

This directory contains Bash scripts for managing Linux users and permissions.

## Scripts

- 0-iam_betty: Switches the current user to betty.
- 1-who_am_i: Prints the effective username of the current user.
- 2-groups: Prints all groups the current user belongs to.
3-new_owner: changes the owner of the file hello to the user betty
4-empty: creates an empty file called hello
5-execute: adds execute permission to the owner of the file hello
6-multiple_permissions: adds execute permission to owner and group, and read permission to others, on the file hello
7-everybody: adds execute permission to owner, group and others on the file hello
8-James_Bond: gives no permissions to owner and group, and all permissions to others, on the file hello
9-John_Doe: sets the mode of the file hello to -rwxr-x-wx
10-mirror_permissions: sets the mode of the file hello the same as the mode of olleh
11-directories_permissions: adds execute permission to all subdirectories of the current directory for owner, group and others
12-directory_permissions: creates the directory my_dir with permissions 751 in the working directory
13-change_group: changes the group owner of the file hello to school
14-change_owner_and_group: changes the owner to vincent and the group to staff for all files and directories in the working directory
15-symbolic_link_permissions: changes the owner and group of the symbolic link _hello to vincent and staff
16-if_only: changes the owner of the file hello to vincent only if it is owned by guillaume
