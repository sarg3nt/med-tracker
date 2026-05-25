# Med Tracker Tasks

The purpose of the MedTracker app is to help track the taking of and purchase of medications and supplements.
This app is primarily meant for the original developer, but can be used by others if so desired.

## Features

- Designed for iOS and MacOS 26 and above.
- Maintains s list of those medications that the user takes.
- Maintains an inventory of all onhand medications.
- Helps the user to track when medications are added to pill containers and when those pill containers are emptied.
- Helps the user to track on hand medications and in order new ones as needed.
- Maintains links to medications to various websites, specifically focusing on Amazon, but others can be added as well. Helps the user order those medications and or maintain Subscriptions through Amazon's Subscribe and Save and or other services. However, for the first release we will focus on Amazon.
- App will know how many pills are in the bottle, how many pills the user takes daily, and therefore how many doses are in a container.  With this information, the application will help estimate when orders need to be placed for more medication and provide a schedule of when those orders need to be processed. It will group this these orders together to help reduce the number of items per order. We'll suggest Amazon subscribe and save patterns.
- will help the user track that they are taking their medications and or supplements with the assumption that they are so that the user does not have to enter that they did it every day and we'll use an exception based so that the user will say I forgot on this day if necessary.
- Will have a an interface to allow the user to correct inventory levels as needed.
- We'll use the most recent Apple interface guidelines And technologies?  for both mobile and desktop applications. We'll be a universal binary for both. No cross-platform development is planned at this time, so let's not worry about that.
- We'll be able to scan a barcode on a medication to help find it in the inventory list and or find it in Amazon and other sites for the purposes of ordering or discovering information about it.
- Each medication will have a set of information that the user can enter. For example, why are they taking it? What are the health benefits that they expect and/or get out of it? What dosage do they want to take, and how many times per day?
- We will support morning, afternoon, and evening schedules, but not all three will be required, so this will be something that is in the settings for the user.
- The AI agent will examine this list of requirements, do deep research on the internet about the list of requirements and features, determine what the best course of action is to create the application, and add other suggested features that align with the goals and this list of given features based on its research.
- The agent AI will ask a series of questions to fill out any gaps or misunderstandings and to surface other features that it recommends to determine whether or not said features will be created.
- We want this app to be created quickly and as fast as possible. So let's not go through too many multiple PRs and phases. I want to get this done in as little time as is possible with as little churn as is possible.
  