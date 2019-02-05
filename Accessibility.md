# Overview
Accessibility is about enabling users with different disabilities to be able to do features within your web application in some way. Disabilities range from all types of human senses such as sight (color blind, blurry vision), hearing (deaf), touch (motion impaired), and even just mental processing disabilities. 

For example, suppose you have a log in form and when you have an error in the username such as too short, you outline that text field in red. It may look minimalistic, stylistic, and straight forward. However, there are some problems with the approach.

1. Color blind users won't know which field is red. Instead, they would be confused since nothing happened when they submitted.
2. Users who have difficulty seeing may not be able to see the outline. You may solve this by adding a message indicating the username is too short.
3. Users who have vision and motion disabilities may resort to tabbing to navigate between elements. Even if they know the problem, they may not be able to navigate back to the username text field. You may solve this by automatically focusing on the field throwing an error.

As we work through different disabilities, we may even make the user experience better for the average user (Intuitive error messages and automatic focusing on error fields).

# Accessibility Topics

## Tab Navigation

Perhaps the most important topic is being able to navigate and focus on interactable elements on the screen. Ideally, if you can complete an action using a mouse, you should allow the user to accomplish the same action using the keyboard and tabbing.

## Screen Reader (JAWS and ChromeVox)

Vision impaired users rely heavily on Screen Reader or Voice Over technologies to help them understand what is on the screen and action they are doing or about to do. To add semantics to the html elements it may be necessary to use ARIA attributes, semantic tags and alt text.

## Color Contrast (Axe extension)

Make sure that the text color has enough contrast with the background color...

## Skip to main content

Allow users who use tab navigation to skip to the main content. Users may not want to press tab * number of times to get past the header and navigation elements. Imagine using a screen reader and having to listen to all the links in the navigation before being able to hear the main content.

**Note that these are just a few of many A11y topics**

# Applying to the EMSI website

Why is accessibility important for us? We want to evangelize and reach people of any situations through the online medium especially for users who are reaching old age and forming some disabilities.

However, as seen in the [POC](https://emsi-e77d5.firebaseapp.com) website, there are many accessibility problems. Actually everything mentioned in the topics section are problems that need to be fixed.

To audit the website, we will need to use Google Lighthouse tab in dev tools and Axe Extension tab. We should also use ChromeVoc to test Screen Reader functionality in Chrome (although JAWS is preferred for IE).
