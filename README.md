# How to replicate blog content on Jimdo

Imagine you use [Jimdo](https://www.jimdo.com/) as CMS. So far so good. Jimdo offers more or less easy and cheap options to publish content, even blogging.

Blogs in Jimdo support categories and tags. Categories can even be queried via simple URLs. Moreover the blog posts published as RSS.

However, as of today Jimdo does not offer to include content from your blog within your site. What are the options:

* use the RSS Feed directly
    * you will not be able to apply any styling
    * you will not able to to filter for categories
    * but you can limit the amount of entries
    * is updated as soon as new blog post are made
* use POWr.io RSS Feed Plugin
    * in the free version there will always be some (powered by) notice which disrupts your website flow
    * the styling options are rather limited (no custom css etc)
    * is updated once every 24 hours
* create everything manually
    * you have to create all the elements
    * you need to update the content manually if new blog posts have been made

Luckily Jimdo allows to inject HTML and Javascript, giving you a lot of freedom.

## The Setup

Just add a new content element to you page and make sure you use the `Widget/HTML` type.

![](images/widget-creation.png)

In the next form simply paste the script code from e.g. `basic_example.html`.

![](images/script-add.png)

**NOTE:** In the editing mode no content preview is displayed. You need to open your site in a new tab or new browser window.

## The Scripts

### basic_example.html

Using the `basic_example.html` allows you to integrate blog posts from your own blog elsewhere on the site as e.g. as a preview and does not need any external providers or tools.

Basically the script fetches your own blog, which could be available at `https://example.com/blog/`.

**NOTE:** This URL can be configured in the Jimdo backend, c.f. [Jimdo Blog Documentation](https://help.jimdo.com/hc/en-us/articles/115005529686-How-do-I-change-the-URL-of-my-blog-posts).

To filter for previously defined categories you can simply append the category to you URL: `https://example.com/blog/category/`. This will show all blog entries matching your provided category.

You can adjust the script with your desired URL at the top:
```javascript
let blogURL = "https://example.com/blog/category/";
```
to adjust the amount of entries included from your blog, you can adjust the number `entries`
```javascript
let entries = 3;
```
This will include the 3 most recent entries from your blog. All other content will be stripped.

## The Drawbacks

### CSS Selectors

This heavily relies heavily on Jimdo's blog structure. It uses CSS-Selectors which may be subject to change by Jimdo. Then the script will need to be adjusted too, of course.

### Loaded content

The more previews you include in one page the more requests will be made to your blogs. Also it will always load 10 (default) entries and after cut it down to the amount you desire. This also means `entries` cannot be larger than 10.

### CORS

As of today does not allow to include the content of your blog in other websites with a differnt URL. If your site is on the domain `example.com` you cannot display blog content, provided via Jimdo, from `elpmaxe.com`.

## The TODO

- [ ] easier styling
- [ ] less Jimdo centric selectors

