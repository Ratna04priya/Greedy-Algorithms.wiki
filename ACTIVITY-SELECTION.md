## code for # ACTIVITY SELECTION 

EXPLANATION -
You are provided with N activities with their start and finish times, represented by array S and F respectively. Your task is to find the maximum number of activities that can be performed by a single person, assuming that a person can only work on a single activity at a time.

Input:
The first line of input contains an integer N denoting the number of activities.
The second line of input contains the elements of S, i.e. start time of each activity separated by space.
The third line contains the elements of array F, i.e. finish time corresponding to the start time of the activities separated by space.

Output:
The maximum number of activities that can be performed. 

Example:
Input:
3
10 12 20
20 25 30

Output:
2


SOLUTION -


// C++ program for activity selection problem.
// The following implementation assumes that the activities
// are already sorted according to their finish time
#include<stdio.h>
 
// Prints a maximum set of activities that can be done by a single
// person, one at a time.
//  n   -->  Total number of activities
//  s[] -->  An array that contains start time of all activities
//  f[] -->  An array that contains finish time of all activities
void printMaxActivities(int s[], int f[], int n)
{
    int i, j,count=0;
 
   
 
    // The first activity always gets selected
    i = 0;
   
    count=1;
 
    // Consider rest of the activities
    for (j = 1; j < n; j++)
    {
      // If this activity has start time greater than or
      // equal to the finish time of previously selected
      // activity, then select it
      if (s[j] >= f[i])
      {
      	 ++count;
      	 // printf ("%d ", count);
          
          i = j;
      }
    }
    printf ("%d ", count);
}
 
// driver program to test above function
int main()
{
    int s[50] ;
    int f[50] ;
    int n;
    scanf("%d",&n);
    for(int i=0;i<n;++i)
    {
    	scanf("%d",&s[i]);
    	
	}
	 for(int i=0;i<n;++i)
    {
    	scanf("%d",&f[i]);
    	
	}
    //n = sizeof(s)/sizeof(s[0]);
    
    printMaxActivities(s, f, n);
    return 0;
}

