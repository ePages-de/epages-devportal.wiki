For the "About the author" section at the end of each post, we collect all necessary information in a YAML file. You can find the `authors.yaml` file here: `_data`.   

The file is sorted alphabetically by author id. Only one entry per author is needed. This entry contains the following information:

* **id**    
The id consists of the first letter of your first name and your whole last name. It is used to match your YAML file entry to the posts you write. That's why you also need to add your id in the [front matter](https://github.com/ePages-de/epages-devportal/wiki/Markdown-Style-Guide). 

* **name**    
The name will be displayed on the top of the post. In most of the cases, it is only your first name. But if there are more people with your first name in the company, you need to enter the first letter of your last name and a dot.

* **full_name**     
This is where you enter your full name. It will be displayed in the "About the author section".

* **description**    
The `full_name` and the `description` are closely connected to each other. The `full_name` starts the sentence and the `description` continues it. So start with lower case. 
You can decide what exactly you want to write in this section. But try to stick to the ones we already have. Start with further information on your position. Afterwards, you can give some insights in your passions and interests.

* **image**   
This image will be displayed as an avatar next to your `full_name` and the `description`. It would be great if you upload an image of yourself, e.g. the ones from the `Department and Members` page or private ones. If you don't feel comfortable with an image of yourself, you can use our avatar image.
Upload your image in `assets.img.pages.blog.authors`. Use your `id` as image name. If you'd like to use the avatar, enter `avatar_male.jpg` for the male one, and `avatar_female.jpg` for the female one.