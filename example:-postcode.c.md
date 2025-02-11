<pre>
/*
 * Demo of writing to post code display.  Must be root.
 */
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <magic1.h>

static int dmemfd = 0;
void to_post( unsigned char val )
{
  if (!dmemfd) {
    if ((dmemfd = open("/dev/dmem", O_WRONLY)) == -1) {
      fprintf(stderr,"Couldn't open /dev/dmem.  Are you root?");
      exit(-1);
    }
  }

  lseek(dmemfd, POST_CODE_BASE, SEEK_SET);
  write(dmemfd, &val, 1);
}

int main() {
  unsigned char val;
  while (1) {
    to_post(val++);
    sleep(1);
  }
  return 0;
}
</pre>