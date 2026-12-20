---
title: Troubleshooting
layout: home
nav_order: 11
---
# Troubleshooting Project Errors
The easiest way to troubleshoot AVAnnotate projects is by consulting the documentation. **Users experiencing errors are strongly recommended to use the search bar at the top of the site to search for relevant guidance (for example, searching “image” or “local” for guidance on how to upload a locally stored image).**  

## Check the Tags
- Check the project's tags. All [tags](https://avannotate.github.io/documentation/pages/tags/) should include URL-safe characters such as alphanumeric [a-z A-Z] characters. Diacritics and accents, commas, hyphen, and numbers [0-9] are allowed, but no periods (.), apostrophes (‘), quotation marks (“), ampersands (&), or other non-alphanumeric characters. 
<table>
  <tr>
    <th>Avoid</th>
    <th>Use Instead</th>
  </tr>
  <tr>
    <td>Jane's Narration</td>
    <td>Jane Narrating</td>
  </tr>
  <tr>
    <td>Jane&amp;lsquo;s Narration (may appear as “Jane’s Narration” in rich text)</td>
    <td>Jane Narrating</td>
  </tr>
  <tr>
    <td>Sale &amp; Trade</td>
    <td>Sale and Trade</td>
  </tr>
  <tr>
    <td>Sound. Diegetic</td>
    <td>Diegetic Sound</td>
  </tr>
</table>  

- Tags can only be deleted on the backend through the tag manager. If annotations with a tag are deleted, the tag will remain in the project unless it is removed in the tag manager.
- If these tag errors are updated in the backend tag manager, the tags will be fixed across all the annotations. Republish by selecting “Publish” in the Site Manager and waiting a few minutes for the site to build. 

## Check AV Media References or URLs
- AV URLS should go directly to the AV resource, not the HTML page where the resource is presented online. The safe URL will likely end in an .mp4, .mp3, or be a direct “share” link from Vimeo or YouTube.
- URLs should also not contain anything other than URL-safe characters (see the note above about tags).
- YouTube content is compatible with AVAnnotate, but may occasionally encounter playback errors. If a YouTube video fails to play and displays a black screen, try adding an annotation of any kind (e.g., “Start of video”) at the beginning of the event (00:00:01). Additionally, some YouTube videos may display a duration of “00:00:00.” Simply type the correct duration in the box to override. If still experiencing playback errors, try locating the content on [Internet Archive](https://archive.org/){:target="_blank" rel="noopener"} instead. 

{: .note }
> If using Vimeo, the size of the video will not adjust in AVAnnotate. It is better to upload the files to the Internet Archive. 

## Check the Spreadsheets
- Use [spreadsheets](https://avannotate.github.io/documentation/pages/templates/) to organize the project's events, tags, and annotations before starting to build the online project. Content is the hardest part of making an AVAnnotate project, and this way, the project will always have a backup.
- There should be NO empty cells in the project's spreadsheets. If one Event description is included, for example, all of the project's Events must include descriptions. If one tag is included for one annotation, tags have to be included for all the annotations.
- Be sure to upload spreadsheets in this order: (1) Events, (2) Tags, (3) Annotations. 
- Consider adding new sets of annotations as separate annotation sets. This gives more flexibility with deleting sets on the backend and filtering annotations on the front end. 
- Clearing formatting – Ensure that all annotations and tags are in plain text. Plain text can include diacritics and all alphanumeric characters (see notes on tags above). It can also include HTML tags for basic formatting. An easy catch-all is to clear all formatting in these ways before uploading to AVAnnotate: In Google Docs, format text as “values only” and format numeric cells (i.e., timestamps) as plain text (Format → Numbers → Plain Text). In Excel, format text to “match destination formatting.”

## Publish Often
- Publish the project's site early and often to identify potential errors and troubleshoot issues as they arise. To do so, select “Publish” in the Site Manager and wait a few minutes for the site to build. If the site doesn’t update, try clearing the browser cache and reloading. 

## Check Before Deleting
- There are some things in AVAnnotate that cannot be deleted without breaking the project. Search the documentation for “delete” before removing project elements to avoid accidentally disrupting the site’s functionality.  
{: .note }
> Example: The 'Default' annotation set *can* be renamed, but *cannot* be deleted. Once annotations are added to the event, *there must be at least one annotation set*. To delete the default annotation set (even when it is renamed), delete the event or create a new set and delete the default annotation set.

## I received an email from GitHub stating “Run failed: Deploy main branch to GitHub Pages.” What should I do? 
Nothing. This email is automatically generated by GitHub when an event is interrupted, but many activities are interrupted during the generation of an AVAnnotate project. If your project still works, please ignore these emails.

## Still stuck? See our [About Page](https://avannotate.github.io/documentation/pages/about/) to get in touch.
