# Linux-IPC-Shared-memory
Ex06-Linux IPC-Shared-memory

# AIM:
To Write a C program that illustrates two processes communicating using shared memory.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Shared Memory

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that illustrates two processes communicating using shared memory.
```
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/shm.h>

int main()
{
    // Generate a unique key using ftok
    key_t key = ftok("shmfile", 65);

    // Get an identifier for shared memory
    int shmid = shmget(key, 1024, 0666 | IPC_CREAT);

    printf("Shared memory id = %d\n", shmid);

    // Attach to shared memory
    char *str = (char*)shmat(shmid, (void*)0, 0);

    printf("Write Data : ");
    fgets(str, 1024, stdin);

    printf("Data written in memory: %s\n", str);

    // Detach shared memory
    shmdt(str);

    return 0;
}
```




## OUTPUT


<img width="1101" height="758" alt="image" src="https://github.com/user-attachments/assets/47c6412c-8b96-4dcf-8f70-a670936ad11c" />



# RESULT:
The program is executed successfully.
