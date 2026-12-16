<img width="728" height="281" alt="image" src="https://github.com/user-attachments/assets/c42b8c2f-c61f-4dc2-a4ef-432e637d6f16" />

Hello, thank you for checking out my project. I really appreciate you taking the time out of your day to explore this. This
project was kind of an excuse to get started practicing VBA. Some aspects of this project could just be replicated with excel, in fact I did end up using the index function to verify the total IBNR that my macro calculated. Essentially, the three buttons in the main menu do three things.

The first button uses the calculate_ultimate_amount() subroutine to tell the user pretty much any value on the claims triangle, whether blank or not. So long as the value lies in the claims triangle, whether it is a realized claim or not, the button will calculate it for you.

The second button uses the IBNR_Calc() subroutine to calculate IBNR(Incurred But Not Reported) amount. IBNR is essentially the ultimate claim amount(calculated as the claim during maximum maturity, in this case 20 years after the claim is first valued, the 240 column in the claims triangle) minus the latest realized claim amount(the last claim amount before a blank space in the claims triangle)

The third button is very similar to the second subroutine. Total_IBNR_Calc() expands the second routine to calculate ultimate amounts, latest realized claim amounts, and IBNRs for all years in order to realize the total IBNR required.

The data used is the fretri1TPL9207 claims triangle from CASdatasets.

And if you run into an error or don't follow the instructions for whatever reason, I have some fun messages for you. You can have some fun and purposely trigger them if you want. I hope you get a laugh out of them. There also might be some oversights that I have missed that might run into the error message as well. This is my first go at this so that might also be the case. I would be willing to welcome some feedback as well so I can get better at this.

Once again, I really thank you for taking the time to explore my project. 
