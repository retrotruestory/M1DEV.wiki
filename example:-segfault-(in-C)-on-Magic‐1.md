* command in minix: cc -o segfault segfault.c
* command in minix to run: ./segfault

content of code for segfault.c
<pre>
#include <stdio.h>

int main() {
	char* nullptr;
	char ch;
	nullptr = NULL;
	printf("\n** Reading from null pointer\n");
	ch = *nullptr;
	printf("** Value returned is: %d\n\n", ch);
	return 0;
}

</pre>
After launching, it will give the following effect:

<pre>
** Reading from null pointer
** Value returned is: 0
</pre>

* command in minix: cc -Wl-z -o segfault segfault.o 
* command in minix to run: ./segfault

content of code for segfault.c
<pre>
#include <stdio.h>

int main() {
	char* nullptr;
	char ch;
	nullptr = NULL;
	printf("\n** Reading from null pointer\n");
	ch = *nullptr;
	printf("** Value returned is: %d\n\n", ch);
	return 0;
}

</pre>
After launching, it will give the following effect:



<pre>
Reading from null pointer
Segmentation fault - core dumped
</pre>


content of code for segfault1.c
<pre>
#include <stdio.h>
#include <signal.h>

void handler(int sig) {
	printf("Caught SIGSEGV, sig num: %d\n", sig);
}

int main() {
	char* nullptr;
	char ch;
	nullptr = NULL;
	signal(SIGSEGV,handler);
	printf("\n** Reading from null pointer\n");
	ch = *nullptr;
	printf("** Value returned is: %d\n\n", ch);
	return 0;
}

</pre>
After launching, it will give the following effect:

<pre>
Caught SIGSEG, sig num: 11
Caught SIGSEG, sig num: 11
Caught SIGSEG, sig num: 11
Caught SIGSEG, sig num: 11
Caught SIGSEG, sig num: 11
...
</pre>

More on this topic can be found in this video: [Magic-1 HomebrewCPU: Fun with Segfaults](https://www.youtube.com/watch?v=vmpsipU_Y1c)