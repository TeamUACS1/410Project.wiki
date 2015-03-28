All of the inserts require the quotation to be taken out when inserting.
This follows Group4's API   
If a value is entered without their database knowing the value a "500" error will be thrown.  
Group4 has mentioned that they will be changing some of their api after Saturday 27th    

Go to http://cmput410project15.herokuapp.com/   
Click Login   

Login as 'admin' pass: 'admin'

Go to "Other server public posts"   
- Notice the posts are from group4's public posts

Go to "Search a post Id on other host"
- Insert "37c1792353234b90abe6f4c9e316fab8" in the text field (without the quotation marks) and press "Check"
- Notice the post is returned from group4s database

Go to "Get specific user posts"
- Insert "d8634b9e2e304323ab18ad16eae7a9fe" in the text field (without the quotation marks) and press "Check"
- Notice the post is from the author's public posts

Go to "Get currently auth'ed user posts"
- Notice the posts displayed are from the currently auth'ed user

Go to "Check friend status between Authors"
- Insert "213f6df00cbe41bbb0e888a62d5780ae" in the first text field (without the quotation marks) and "40e454acecf84e7684771031c3c78751","5234a3e9c05a42a8b45735ec80cc679a","073da573c0794ddb85cfd9800dd56196", "b3a4098b5de94dd08d1672726737a27b" (without the quotation marks and separated by spaces) and press "Check"
- Notice the first author's friends is extracted from the list of friends and displayed

Go to "Make a friend request to another node"
- Insert "d8634b9e2e304323ab18ad16eae7a9fe" (without the quotation marks) in the first text field, "mrX" in the second text field and "213f6df00cbe41bbb0e888a62d5780ae" in the last field.
- Press "Check" and you will be given the status of the friend request

Go to "Get a post if the provided user is FOAF with another"
- Insert "c5dfe13b15084fd49e08c90f8b244537" (without the quotation marks) in the first text field, "d8634b9e2e304323ab18ad16eae7a9fe" in the second text field and "073da573c0794ddb85cfd9800dd56196",
    "40e454acecf84e7684771031c3c78751" (without the quotation marks and separated by spaces).
- Press "Check" and notice the post being displayed
