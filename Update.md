Ok everyone please weigh in. I was thinking of how to reduce complexity. So we had previously discussed or I shared an idea to do some crazy things. I was kinda thinking of the stuff that Russ was saying with the 3D geometries and such. I dont think we are on board and honestly I dont even have the first idea where to start so.....

I wanted to share a new approach now before we are pigeon holed with a bad idea and too much to do. I also think this idea will make scrum easier.

Book class:
  float thisAvgRating;
  float thatAvgRating;
  float shortAvgRating;
  float longAvgRating;
  //other normal book stuff

User class:
  //blah blah normal stuff
  float likesFiction;  // -5.0 - 5.0
  float likeLongBooks; // -5.0 - 5.0
  //other

Now if say I like this, that and other things when we make a new user. 
 
So user Chris. Likes long nonfiction old books. His favorite genre is Biographies.
He gets an initial list based off genre but we crawl the books and see if there are better books based on my taste. Simple modular and scalable. We have authors we can add a field to the users and one to books and it all works the same.

Crawler Class:
  for all parameters. isThisBetterMatch(); than what we are already recommending
  
Ok still pretty simple... time for magic.

Now if I am a person that really likes long books, and the avg rating among others that like long books is 4.6.
if I am out of a range say I think it a 1. Well apparently it being long isnt selling me so, my love of longBooks goes from a say 5.0 to a 4.9.

Can probably see where this going, obviously If I am at 4.9 and i vote this book way over the average I can get bumped up. The other side works the same way just reversed. Maybe some counter intuitive math with it but still fairly simple. 

Now we have another vector to make recommendations. If my meta scores end up -3.4 , 4.6 , 2.1 , and someone else with scores similar recommends a book 5 stars, I want to take that into consideration. 

I think this idea lends better to the group working together. The team needs input, there are 11 members and only a handful working on it. (i'm so humble but skilled guise) 

I stumbled upon this page while browsing 'explore'. My suggestion would be to use a larger scale for your meta scores, and avoid negatives and doubles. In the event that you will be accessing this number, it will make your meta more compatible with any methods that may use it. Also, you should probably make this wiki a bit more secure; whoever is the owner of this GIT page should restrict wiki editing to contributors ONLY. Finally, your punctuation sucks.

Readers:

Christopher Nellis
Bryan Garcia
