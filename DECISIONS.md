# Decisions





                                                      Gap CLosure 
“Pickup times are wrong.” How often, and out of how many pickup orders? Dev’s PM pack has this.
There are no options to choose pickup times, and the checkout only has an order number, no confirmation email/text, and also no final pickup time est. 

                                             The fix pretending to be a problem. 

 The problem of that solution would be that people often re-order the same and may not want to complete their order if they have to continuously do it. Having the ability to have a foundation even if you later want to add or change something to it is convenient. 


                                              The constraint nobody wrote down.

The constraints of having no tooltip, no popover, no accordion, table, pagination, or avatar, are all negatively impacting the app. Because rail has these constraints, the nav could be harder to read on a smaller tab and thus easier to make mistakes for both staff and guests. Another other thing is the backup of tables and popovers. Both of which help tremendously aid in leggability, and trustworthiness. In the legacy folder the estimated time is constantly set for 20 minutes, this will not change unless stopped during a rush. 



-----------------




                            Option A: Pickup times are shown before checkout
- In one sentence: Users are able to choose pickup times,before checkout, and are presented restaurant contact information if needed for different days, or times.
- What it costs the user: User would have to think about pickup time prior to starting to place order
- What it costs the system, including build effort:Low cost. No real new change just accessing the pickup times that are blocked off in the system
- What it assumes:User may not be able to pick up order asap.
- What would kill it?:Users miss the indication to choose a pickup time 



                  Option b: Live updates of pickup times and estimated time delays
 In one sentence: - Users can change pickup times with ones available, and also be notified of the window of wait time depending on the rush (10, 15, 25 minutes,etc.)
- What it costs the user: Would have updated information so it  could feel overwhelming to some users
- What it costs the system: Could be a higher cost for the system as it would mean having somewhat live update times during rush hours or when exceeding a certain amount of tickets. 
- What it assumes:Customer needs to know the exact time, and if not the estimated time range before placing order.
- What would kill it?:Users do not focus on the estimated time and only come during pickup time, and are upset that the time in inaccurate during a rush 

       Option C: User can choose pickup times, and there is a final detailed  confirmation page 
 - In one sentence: - Customer can change pickup time before and after checkout, they will also receive an order number, confirmation email/message, and pickup instructions
- What it costs the user: User would need to thoroughly readback feedback to prevent errors and miscommunications on both parts
- What it costs the system: Low cost. No new additions to the system other than a fully completed confirmation page with interactive elements( connecting an email or number for confirmation receipt) and also just general html text of instructions and and order details.  
- What it assumes:Customers need a full visual summary of order, in order to feel as ease and trustful of pickup time and procedures.
- What would kill it?:Users do not read over the summary, and are confused when arriving at restaurant


                                                      Rail.md Components used
  - I would most likely use .rail-card to create a div for text information for option c. I
  - For option b, one could use .rail-select__dropdown ,rail-select--open, .rail-select__option, to add the dropdown options for pickup times. I would also use aria-live and badge under toast section of rail.md to send live updates of pickup tines.
  - For option a, I would use a card, that had .rail-button, to indicate the dropdown interactivity before users continued checkout process. 



---------

                                              Week 4: Studio A - Direction and Constraint
Marisol, thank you for your feedback. My followup question is, does the estimate not being able to change mean that the set expected time set by the restaurant for guests to see cannot change (no matter the rush or delay)? During my week three experiments, 2 of 3 participants felt the order process felt incomplete due to the lack of a detailed confirmation page. At the end of both tests, the participants asked me how to see or change pickup time (which you cannot) . 

I accept that the estimate does not have to change, in order to fix the gap in information users experience during the checkout process. I choose option c, it leaves the estimate alone because it leaves changes or questions of pickup times up to a direct phone call to the restaurant itself. I would most likely drop B just for the higher difficulty and change to the system it would bring. 

In option C, during a rush guests are given a pickup time with a choice to update it if they call. However, the tradeoff is that users would most likely get the wrong pickup time for an order during a rush and could lead to negative reviews and experiences for the guest at pickup.The changes being made to create option c, are easily reversible, cost effective, and simple. The reversibility would not cause a burden to the system. 




-------------
                                            FIRST SCREEN: USE OF STATES
Needs default, focused,pressed,hover,loading,success button states 

The rest don't apply because you wouldn’t encounter a disabled feature on this page.You also would not encounter a high risk error interactive element found under destructive state.  


                                            SECOND SCREEN: USE OF STATES
Needs default,hover,pressed,loading, button state

Because this is the final page and is more of a summary than anything else, there is no success state needed as this is the success page. The other states I listed are needed because of the two buttons available on the page to review the cart and to go back to the home page.


-------------
                                            New text in the checkout cart: 
I started with a two sentence summary telling the user to review their cart and then choose pickup time. 

I chose to create a longer page where you first review your cart items, and then right after choosing a pickup time. 

You then have the choice to change a pickup time, and are reminded of that time throughout the process. 

There is also a section after order name, that is for special requests/important order related information.

I also added the phone number of the restaurant for direct questions and interaction for guests who need the extra help.
 
                                          New text in the confirmation screen: 
I wanted to keep it simple, and straightforward. 

 I added text to summarize the order number, name, and pickup time. 
 
I also added instructions for pickup

There is also the phone number repeated so that guests changing pickup times could call.

I added two buttons one for home and another to review order items placed, this is to encourage interactivity with the user. 

------------- 



                                Why I wouldn't have an additional loading screen
The current loading screen jumping straight to confirmation worked fine, it was just the lack of information on the page. 

                                                    Error message
The customer needs to put their name for the order confirmation so it can move forward. 


--------
| Screen | Default | Hover | Focus | Active | Disabled | Error | Empty | Loading | Why the others don’t apply |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **Payment (before)** | yes | yes | Yes | yes | no | no | yes | Listed above | Hint: does anything here change in your design, or only the time line? |
| **Order placed (your change)** | Yes | yes | Yes | Yes | No | No | No | Yes | Hint: can this screen ever be empty? Can it fail to load? |




                                                    Comparison report 
                                                    1. Method
Script used: identical to Week 2 / changed (explain)
If you changed a task, the wording, or the order, say so here and say what it does to the comparison. A changed script doesn't fail the assignment. Hiding one does.
Participants: two — the same two from Week 2 if you got them, otherwise two fresh recruits. Say which.
<img width="610" height="118" alt="image" src="https://github.com/user-attachments/assets/fd0e2b22-957a-4880-abcc-dedb9578c58d" />



