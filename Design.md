![Design Diagram](https://github.com/wongno/wong-noelle-webdev/blob/2017-summer-2/public/project/diagram/uml_diagram.png)

<h1> Domain Objects</h1>

1. Animals which could be any sort of animal: dog, cat, bird, rabbit, other, also have id, location, name, age, gender

2. Animal Profile: which consists of the animal’s description, photos, and videos.

3. Dogs, cats, birds, rabbits, scaled, other are all kinds of animals

<h1>Users</h1>

There are two types of users: Animal Shelter and Adopter. Each has an id, location, email, and phone number.

1. An Animal Shelter has a list of animals they want to put up for adoption, a description, and a name.

2. An Adopter, or a person would like to adopt an animal, has a list of animals they are interested in adopting, a firstName, a lastName, an age, and a bio.

<h1>User to User Relation</h1>

1. Shelters can contact users interested in a specific animal

2. Users can contact shelters

<h1>User to Domain Object Relation</h1>

1. Adopters can mark which animal profiles they are interested in or un-mark them
 
2. Shelters can add or removed animal profiles

<h1>Domain Object to Domain Object Relation</h1>

1. Each animal has 1 animal profile associated with it

2. Animals are made of up dogs, cats, birds, rabbits, and others
