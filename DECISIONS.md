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


                                                      2. Raw results
<img width="610" height="443" alt="image" src="https://github.com/user-attachments/assets/61327791-39de-4a13-b4b7-ef613b6887b8" />

Both participants cut their time for the first task in more than half(Task 1)
User 2 used the continue browsing button when removing an item from cart while user 1 clicked remove and added another of a different item(Task 2). 

It took user one in the first experiment 5  minutes 10 seconds to complete and user two took 6 minutes. In the second experiment it took user one 1 minute and 24 seconds to complete and user two, 3 minutes and 30 seconds to finish 
User 1 completes the task 3 minutes and 46 seconds less to complete faster than before
User 2 completed the task 2 minutes and 30 seconds faster than before

Task 1-5 user 1 difference: 
Task 1: 1 minute and 46 seconds faster 
Task 2: 5 seconds faster 
Task 3: 22 seconds faster
Task 5: 1 minute and 29 seconds faster  

Task 1-5 user 2 difference: 
Task 1: 1 minute and 36 seconds faster 
Task 2: 4 seconds slower 
Task 3: 11 seconds faster
Task 5: 35 seconds faster

                                                  3. The pre-registered measure
The measure I named in Week 2:Participants can choose pickup times, and later confirm what final pickup time, and order summary is presented. This must be for both participants with no expectation. If participants feel the checkout process is incomplete and they are unsure of pickup times the measure is failed.

The threshold I set:User 1 and 2 can complete their tasks faster than before. 

What happened: Both users were able to find every part of tasks in the script and complete them faster than the first experiment. Users both felt order was completed and pickup time was working. 

Did I hit it? yes / no / partly, and how
Yes Users both completed tasks, and faster. 

                                          4. Why this comparison is unfair to the original
  
1)I retested the same two people I had used for the first experiment. Luckily enough time had passed where they weren't doing things out of memory, but rather going through the script as normal. I noticed right away the difference of comfortability, and making things more simple (such as the ingredients being changeable when selecting menu items and having a spot for special requests in the end), I also noticed that less questions were asked than the first time. There is a 20 year age gap between the two users and although user 2's first language is Spanish, they were able to easily navigate through the website. For user 1, she was able to maneuver quicker because she kept her order small and simple. It took her 3 minutes and 46 seconds less to finish all 5 tasks. She noticeably took a lot less time reading when she was adding to her cart due to how I simplified it. She was no longer spending time reading and writing special requests but just clicking off ingredients she didn't want. It wasn't until later in the cart that she was to write down the special requests(to feel secure). Another note is that she was the only user of the two to ask me about calling the restaurant if she wanted more than an hour later for pickup and that she quickly was able to locate the phone number to answer her own question. The last thing I noticed for her was the difference in reaction in the confirmation page and how she knew her next steps when previously she was confused. Now, user 2 also had a lot faster time of completion with 2 minutes and 30 seconds less. In the first week 2 tests, he was very detail oriented and spent a lot of time reading and making sure things were removed that needed to be (for task 1-2). This time, he was able to quickly locate all the items and remove what he needed to. The only part that confused him was in task 2, where he decided to remove an item in the cart and went back to browse instead of adding another of what he already had. But, just as user 1, he felt completed and had no questions at the end of his order. 


                              Synthetic data. What's fake in your build, and how does that make tasks easier? 
The payment method and tip transactions are fake, but allow a real simulation of what the checkout process would look and feel like. 
Scope. How many screens does your build cover, and what does the current version have to carry that yours doesn't?
My build covers standard mobile and desktop in the checkout process screens including menu, cart, and confirmation, and errors. 

            Missing business reality. What's absent from your build — upsells, legal copy, edge-case items, real menu volume?
I would say calls to actions and deals are really missing from the website to make it feel more realistic. Right now, it's less of an interesting design and more of functionality. Liabilities and legal writing and warnings are also not seen in my rendition. 
Tester expectations. Your participants knew it was student work. How forgiving did that make them?
I think they came with little to no expectation and more just hoping that the process felt smoother than the original process(which it did). 

                                                          Moderator effect. 
I tried my best to not influence the way they did things with how I answered the questions. I tried to only answer in ways that they would have to look for a solution (such as when user 1 wanted to make a call to the restaurant). 
                    
                                                            Two of your own


 7.I don't believe that the session went smoother being I moderated the first, I honestly barely spoke and let issues arise where they did. I believe that the users both experienced an easier path with my redesign and if I had interrupted or step in more then I would believe my moderation played a bigger role. 
 
8. I chose not to change the role card even though I believe that it could be reworded, because I wanted to make sure I was comparing the same tasks so that time is a solid piece of evidence of change. I think that I should have tried to make the role card more broad to leave for more interpretation or free range.

   
              The honest question: how much of your result do you think is the design, and how much is everything above?
I think that my result is honest, I think that the overall script and tasks were straight forward and realistic. I think I nailed the real issue of the process of both users and was able to find a solution that was not over-bearing or complicated. I reached my conclusion and although improvement could have been made to the role card, I think that both my moderation of the tests and the test itself ran smoothly both times. 



                                                      5. The framing sentence
 Before this could ship, we'd need to run a standard A/B live testing with 50/50 participants measuring two different designed checkout process screens, and the result that would settle it is which percentage of the two groups could best complete the task given to both(in this case would be similar to role card)

                                                     6. What I'd change now
In hindsight, I now believe I would focus a bit more on design as I think my layout, sizing, and color choices can be a bit confusing (things tend to blend in together rather than stand out). I believe that the user was able to complete the task easier because of the role card. I believe if I tried to make it broader, and also had a more complicated task the user could run into more errors (such as pickup up after than the times listed under pickup). In my tests, I noticed the user having to scan and re-read things instead of automatically knowing where to go and what to press. Adding things like a call to action or a large pickup time drop down and ETA, would facilitate the process. 


--------
                                                    Part 1 — Iterate on the sessions

“What if I cannot be there within an hour and need more time?”. User 1 felt as though her inability to choose a later time in the day for pickup time was stressful. 
“Why is the add and subtract item below the item?”. User 1 felt that during checkout, her cart was harder to read due to legibility issues of hierarchy. 
“What do I do next”(User 1), “Where do I click?”(User 2). Both users had a bit of a harder time in checkout than in confirmation. This is because I think a lot of things on the page had similar looks, background, colors, so it easily could blend in. 

                                                            Change something.
 For each change: the finding, what you changed, and why that change addresses that finding. Before and after.
To help the stress, I would make the time span for pickup a bit more varied. But to also aid in later times, I placed the phone number with instructions for the user to contact for any questions or concerns about pickup time/time changes. 
I agree with her take, and although user 2 was not as vocal he spent more time re reading the cart to make sure his items were correct when asked to make a change to it in a task. To fix this, I would change the color of the item's name to provide separations for where each new item starts. 
To help any illegibility issue when in checkout, I would change the font sizes and dramatize the important things more (pickup times, buttons, menu items in cart). Before a user may have to double check before clicking anything, but if they are Dramatized then it would fix that issue. 

  
                                                            Name what you're not fixing
I changed the pickup times to be noticeable, with the mark color from rail to exemplify importance, also increasing the font sizing and placing  it on top of the pickup time button drop down. (This was not specified before and continued to follow the sizing and colors for primary fonts.
Adding specification for the tip amounts and interactivity in the checkout process. Before, Figma created its own layout and tip options without ability to interact, only as text.
Although the layout spec was given to Figma I had to specify to follow the Standard mobile and desktop densities, as well as some minor placements and alignments.
The buttons were being created following the rail system, but not the specs I added for hover and background color. I changed this to make sure the color was red and then the hover and loading icon were all present during interaction. This color change also helps users visualize where to click. 

                                                              Re-run the test 
With the right specs, Figma understood how to create the layout, sizing, and appearance I wanted for the flow of the checkout and confirmation page. The font changes were another gap I didn't realize before that needed to be specified and called while re-running the test. 



