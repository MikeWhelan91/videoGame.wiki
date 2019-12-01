###Styling 

Angular materials was the primary style for this application. 
I attempted to use bootstrap but the code was looking increasingly ugly so I made do with using basic classes and css.

The hardest thing to do was line up the mat-panel-title elements. They were all over the place.
Below is the snippet of code I used for this. 

 
` .headers-align .mat-expansion-panel-header-title,
    .headers-align .mat-expansion-panel-header-description {
      flex-basis: 0;
     }

   .headers-align .mat-expansion-panel-header-description {
     justify-content: space-between;
     align-items: center;
    }`