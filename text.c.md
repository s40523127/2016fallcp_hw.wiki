#include <stdio.h>
/* use y:/dm/bin/dmc
compile and link: dmc test.c
execution: test.exe
*/
 
main()
{
   int value = 1;
 
   while(value<=5)
   {
      printf("Value is %d\n", value);
      value++;
   }
 
   return 0;
}