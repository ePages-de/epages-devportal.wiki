In order to view a blog post on your localhost (rendering it) that is not yours, check out the related branch. That way, you can also run the tests.

Follow these steps in order to prepare for checking out a branch (**Note**: this guide is only for SourceTree users):

1. Open SourceTree.
2. Click **Repository** --> **Repository settings** (at the top of the screen).
3. Click **Remotes**.
4. Click **Add**.
5. Choose a meaningful name as Remote name, e.g. the name of the branch owner.
6. To enter the URL/path, follow these steps:
- Go to the GitHub profile of the branch owner (if you do not know the user name, ask the owner)
- Go to the personal epages-devblog repo of the branch owner.
- Click **Clone or download**. 
- Copy the path.
- Paste the path into the URL/path field in SourceTree.
7. Click **OK**.
8. Click **OK**. --> The Remote name will be shown in the left sidebar in the Remotes section.
To finally check out the remote branch:
9. Double-click the Remote name.
10. Click **Fetch**.
11. Click **OK**.

You can now render the post and run the tests as you know it from your own branches. For more information, see [Getting started](https://github.com/ePages-de/epages-devblog/wiki/Getting-started). 
