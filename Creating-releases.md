## General information

To get a better overview of technical changes, we use releases. Releases automatically include everything on the branch (until the last commit). 
The releases have a set title structure: 
**v1.2.3**   

The title is divided into three levels, according to the significance of the changes:
 
* Minor changes (e.g. Minor design changes, small bugs; last number)
* Normal changes (e.g. new features; number in the middle)
* Major changes (e.g. new framework; first number)

The most typical one for us is the second one. Create the title of the new release by increasing the relevant level by one.

**Note**: Releases are only used for technical changes. Do not use releases to publish a blog post.

## Creating a new release

1. Make a new pull request on the repo.   
   **Note**: Choose _master_ as base and compare to _develop_. 
   
   - Create the title of the new release as mentioned above
   - Use the comment section to enter a list of the release-related changes

2. Merge the pull request (either by Unai M., Unai A., Christoph or Birgit)

3. Go to the _release_ tab.

![](https://github.com/ePages-de/epages-devblog/blob/develop/resources/release_area_example.png)

4. Click on "_Draft a new release_"

   - Take the release title as Tag version
   - Choose @master as your target
   - Adapt your title to the following structure: Release _Title of your release_, e.g. Release v1.2.3
   - Copy your change list from the comment section of your pull request and paste it into the description section

5. Press "_Publish release_"