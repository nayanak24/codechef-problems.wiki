#include <stdio.h> 


int main(void) {

	// your code goes here

	int t;

	scanf("%d",&t);

	for(int i=0;i<t;i++){

	    int pa,pb,qa,qb,p_great,q_great;

	    scanf("%d%d",&pa,&pb);

	    scanf("%d%d",&qa,&qb);

	    if(pa>=pb){

	        p_great=pa;

	    }

	    else{

	        p_great=pb;

	    }

	    if(qa>=qb){

	        q_great=qa;

	    }

	    else{

	        q_great=qb;

	    }

	    if(p_great<q_great){

	        printf("P\n");

	    }

	    else if(p_great>q_great){

	        printf("Q\n");

	    }

	    else{

	        printf("TIE\n");

	    }

	}

	return 0;

}
