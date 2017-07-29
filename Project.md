<h1> Project Description </h1>
Humane societies and animal shelters are filled with many animals who need homes and people to care for them.  People typically do not opt for adoption when looking for a pet, but those who do typically begin their adoption search by looking for animals online before going to shelters.  Consequently, a huge aspect of adopting an animals is the animal’s online presence.  If the pet doesn’t have attractive photos or detailed information about its physical or personality traits, it is less likely to get adopted.  Additionally, the process of adopting animals can take a lot of time, which may deter people from wanting to adopt as well. Due to this, many great animals are left in shelters, without homes.

My Web app aims to remedy this by creating a social, profile website for adoptable animals that can be used by people looking for adoptable pets or those who are putting their animals up for adoption.  Specifically, users or organizations who wish to put up animals for adoption can easily do so by creating an attractive, customizable animal profile.  For example, when creating an animal profile, users have the option to upload multiple photos and videos of that animal.  Additionally each profile would have required information about the current location of the animal, its age, breed, gender, and many other details.  This enables other users to easily search for adoptable animals in their area.  Users who are looking to adopt will have profiles about their own location, living space, other pets, and more.  This allows users and organizations to share information more quickly and effectively to speed up the adoption process.  Users can also easily keep track of which animals they are interested in adopting by flagging them.  Once flagged, shelters in charge of that animal will be notified and they can look at the users profile to contact them. I will utilize the Petfinder API.

<h1> Domain Objects </h1>

1. Animals which could be any sort of animal: dog, cat, bird, rabbit, other, id, location, name, age, gender

2. Dogs, are a kind of animal, which come with a name, age, size, breed, gender, location

3. Animal Profile: which consists of the animal’s description, photos, and videos.

<h1> Users </h1>

1. An Animal Shelter with animals they want to put up for adoption. They have a location, name, description, and a list of animals available for adoption.

2.  A Humane Society who would like to put animals up for adoption.

3. A person would like to adopt an animal. They have a name location, name, bio, age.

<h1>Goals</h1>
<h2>Animal Shelter</h2>
1. An animal shelter can create profiles for each of its animals it wants to put up for adoption.  They can also contact those who show interest in adopting their animals. They can add and remove animals as necessary.

<h2>Humane Society</h2>
2. A humane society can create profiles for each of its animals it wants to put up for adoption.  They can also contact those who show interest in adopting their animals. They can add and remove animals as necessary.

<h2>Adopter</h2>
3. A person can search and find animals they are interesting in adopting.  They can contact the shelter that houses them. They can un-flag animals they are not interested in.

<h1>User to User Relationships</h1>

1. Shelters can contact users interested in a specific animal

2. Users can contact shelters

<h1>User to Domain Object Relationships</h1>

1. Users can mark which animal profiles they are interested in 

2. Shelters can add or removed animal profiles

<h1>Domain Object to Domain Object Relationship</h1>

1. Each animal has 1 animal profile associated with it

2. Animals are made of up dogs, cats, birds, rabbits, and others

