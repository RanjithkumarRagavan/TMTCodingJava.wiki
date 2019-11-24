# Requirement:
You will be developing a native application for home page feeds. This page displays current feeds in various forms like text, image or combination of both.
Below are the details needed to construct a sample native application based on a public REST API.
API
A sample REST API that returns a list of pre-defined result: “https://private-8ce77c-tmobiletest.apiary-mock.com/test/home”
The API returns a list of view models to be rendered as a list-view (UITableView or UICollectionView either works)
Requirements
These requirements are rather high level and vague. If there are details omitted, it is because we will be happy with any of wide variety of solutions/creativeness. Don’t worry about finding “the” solution.
1. Query the rest API for receiving the home page response.
2. Display the data by constructing a list view.
3. The view(s) should dynamically set the height based on the
content.
4. All texts in the view(s) should be displayed (no truncation)
5. The view(s) which have image should set the height dynamically
based on image resolution in the API response.
Ex: Images in the API response can be a rectangle (higher width/ higher height) or square.
6. All image + text models should be rendered with UI hierarchy as below:
• Image will take the entire cell
• Texts will be displayed on top of the ImageView beginning
from bottom of the cell

# What is Important
• Proper functionality, requirements met.
• Well-constructed, easy-to-follow, commented code (especially
comment hacks or workarounds made in the interest of expediency (i.e. // given more time I would prefer to wrap this in a blah blah blah pattern blah blah)).
• Proper separation of concerns, best-practice coding patterns (MVVM or VIPER or RIBs)

Result:

Demo Video:
https://drive.google.com/file/d/1okOM_JX9dpeeFkSys7Pd78BXw_xjTwgq/view?usp=sharing
[Demo Video](https://drive.google.com/file/d/1okOM_JX9dpeeFkSys7Pd78BXw_xjTwgq/view?usp=sharing)

First Image:
https://drive.google.com/file/d/1mu6sVyOmOI0rE0icTrrPpaGwkkNPCHJ6/view?usp=sharing
![](https://drive.google.com/file/d/1mu6sVyOmOI0rE0icTrrPpaGwkkNPCHJ6/view?usp=sharing)

Second Image
https://drive.google.com/file/d/14X_OpifyCAlYCkGhbspxNChbv40DNPuF/view?usp=sharing
![](https://drive.google.com/file/d/14X_OpifyCAlYCkGhbspxNChbv40DNPuF/view?usp=sharing)