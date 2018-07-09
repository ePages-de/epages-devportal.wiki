If you are not used to Markdown or text editors, you can work with Jekyll. To work in there, you have to use your terminal and Docker. 

## Initial steps

You need to complete the following steps only once:

1. Fork the epages-devportal repository.
2. Clone the forked repository.
```
$ git clone git@github.com:YOUR_USER_NAME/epages-devportal.git
```
3. Install Docker for [Mac](https://www.docker.com/docker-mac) or for [Windows](https://www.docker.com/docker-windows).

After you completed these steps, you are ready to write your blog post. You need to perform the following steps every time you want to start/continue writing on your post:

1. Enter the epages-devportal folder
```
$ cd epages-devportal
```
2. Run the folder with `$ docker-compose up`.  

3. Go to `http://localhost:4000/admin/collections/posts`  

4. Open the folder of the current year.  

5. Click **New Post**  

## How to write the post

The page for creating a post is separated into three main sections: 

### Title section 
Choose a meaningful and interest arising title.

### Body section   
Enter your text in this section. Keep your sentences short for a readable and portable source text and write in American English. Use one sentence per line.

```
This is the first sentence.
This is the second sentence.
This is the third sentence.
```

You can modify your text by the following options (explained from left to right):

- **B:** To write bold  
- **I:** To write italics
- **H:** To create a heading. By clicking it once, you create a level one heading. By clicking it twice, you create a level two heading and so on. As the level one heading is automatically used for the title of your post, use a level two heading for your first heading. Exception: For interview blog posts, use level three headings (### h3) for the first heading.  
  
Level one heading:   
# This is a level one heading  
Level two heading:   
## This is a level two heading  
Level three heading:   
### This is a level three heading    

Use a spacing before and after your heading
```
... text before heading.

## Heading 2

Text after heading...
```

* **</>** for code snippets. You can either mark one word, more words or even whole sentences as code. 
* **"** for quotes. In case you want to quote somebody or highlight parts of your text in the following way:   

> In case you want to quote somebody or highlight parts of your text.

* **Unordered lists** (like this one)
* **Fully numbered lists**  like the following example:

1. This is the first list item
2. This is the second list item
3. This is the third list item

* **Links**: Write your sentence naturally, then go back and mark the most appropriate phrases as a link. Do not title your links as "link" or "here". By using this option, your phrase will be marked with square brackets []. Enter the link in the round brackets that appear right behind the square brackets: `(http://YOUR LINK)`.
* **Images** to add an image to your text. By clicking this option, the following phrase will appear: 
`![](http://)`. Enter an alternative text in the square brackets. Instead of the http://, enter the relative path to your image (see [Image handling](https://github.com/ePages-de/epages-devblog/wiki/Header-image-handling)). 

Apart from that, you can use emojiis. 

* If you want to use an emoji, open [Emojipedia](https://emojipedia.org/) or any other website with emojis. Search for the emoji you want to use. Copy the emoji and paste it directly into your blog post. 

### Metadata field section

To ensure a consistent layout, you need to add metadata. 

1. Click _New metadata field_ 
2. Enter the bold part of the following list in the first small textbox instead of _New field_. Enter the the related text in the second larger textbox. Add _New metadata field_ for every list item. 

- **layout**    
For every blogpost you need to enter _post_
- **date**   
Choose the day the blogpost will be published
- **header_image**    
Enter the name of the image in the following format: public|private/_image name_._file format_, e.g.: public/jellybears.jpg. Take into account the information concerning [image handling](https://github.com/ePages-de/epages-devblog/wiki/Image-handling)
- **category**    
Enter the key of the category that relates best to your post. Choose only ONE category:  
  api-experience: API Experience   
  coding: Coding  
  events: Events  
  language-and-localization: Language & Localization  
  methods-and-tools: Methods & Tools  
  on-the-job: On the job  
  tech-stories: Tech Stories  
  techcomm-and-socialmedia: TechComm & Social Media   
  ux-and-design: UX & Design
- **tags**    
Enter tags, that relate to your post in the following format: ["tag1","tag2"]
- **authors**    
Enter your name in the following format: ["Your name"]. If there is more than one author, use the following format: ["Name 1", "Name 2"]
- **about_authors**    
Enter your author id of the author YAML file in the following format: ["id"]. If there is more than one author, use the following format: ["id 1", "id 2"].

Optionally, you can adjust the header image:
- **header_position**    
Define which part of the image is shown in the header of your post. The default setting is center but you can also choose bottom or top.
- **header_overlay**    
If you chose a light image, the white title is hard to read. Thus, you can darken the header image by adding _true_.

Here's an example of a metadata field: 

![](https://github.com/ePages-de/epages-devblog/blob/develop/resources/metafield_example_docs.png)


6. Click **Create**.

7. Make a pull request on the master branch (if you need help with this, ask Birgit or Christina).