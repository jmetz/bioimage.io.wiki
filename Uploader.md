# BioImage Model Zoo Uploader

BioImage Model Zoo Uploader

The aim is to simplify the uploading workflow for the model zoo website. The current uploading workflow:

- User login using their own Zenodo account at [https://bioimage.io/#/upload](https://bioimage.io/#/upload)
- Then they select their model package (zip)
- The uploader using pyodide to load `bioimageio.spec` module to run check through the yaml file to validate the model (aka `static validation`)
- If the static validation passes, the user proceed to the uploading process
- Our uploader then uses zenodo file upload api (together with the user’s token) to upload the files on behave of the user
- At the end of the uploading process, we send an HTTP request to [a netlify based serverless function](https://github.com/bioimage-io/bioimage.io/blob/main/netlify/functions/bioimageiobot.js) to trigger github actions workflow to detect the new deposit
- Then the CI in [the collection repository](https://github.com/bioimage-io/collection-bioimage-io/) will run to check new model (by querying public record with `bioimage.io` in keywords, added by the uploader automatically), if a new model is found, we create a PR at the collection repo, and the user's github id (if provided) will be tagged in the repo.
- If everything passes, one of the admin member will merge the repo, the new record will be integrated, see [file changes example](https://github.com/bioimage-io/collection-bioimage-io/pull/638/files).
- If it fails, we will need to contact the model uploader, via github or email to instruct them to correct their model and upload again. Since zenodo only allows create new version, a new version of the model have to be uploaded and we close the current PR (mark the current version as blocked), then the CI will run to discover the new record, the whole process starts again.

![image](https://github.com/jmetz/bioimage.io/assets/1950756/d33d76eb-7ca6-468e-b985-bb6c443111dd)

![image](https://github.com/jmetz/bioimage.io/assets/1950756/ee8e9c6f-ab5a-450d-a905-fa5c51222127)

## Issue of the current uploading

The main issue of the current uploading process is that it’s too complicated to fix failed models. The user need to upload new version, close PR to block an item, and redo the whole process. We also require the user has a github account, which is not everyone does.

## New model uploading workflow

We would like to improve the uploading. Here is the user story:

- Lisa is a biologist who used cellpose, she retrained a model in cellpose desktop software and she exported the model as [bioimage.io](http://bioimage.io) compatible format (assuming that cellpose already support that)
- Now Lisa want to share her cellpose model with the community by uploading to the model zoo
- She go to [https://bioimage.io/#/upload](https://bioimage.io/#/upload), and she sees a drag and drop interface for loading the model package, the interface said it’s only support zip, she can also click to select the file.
- She then drag and drop the file to the file upload field. She sees a spinner and a message saying loading the model, then a form with model information (RDF information) showed up.
- Here is how the form looks like:
    - The form has a  sidebar on the left, and the main area on the right
    - In the sidebar, it contains a list of files contained in the model package. In the bottom of the left sidebar with files, it said she can drag and drop more files to added to the model package.
    - the default file selected is the rdf.yaml file
    - on the main area of the form, she can see basic information about name, description, tags, etc. She can change any field, add more information etc. She can also see an animal name and icon assigned to her model, she can change another one if she don’t like the randomly generated one.
    - If she click other files, she can either preview or see basic information about those files in the main area.
    - In the bottom of the main area, there is a button named “Validate the Model”, if she clicks, it tells her whether model is valid, or a list of error she need to fix (the error can be missing field, missing model weights file etc.)
- After she validate and fixed the error, and she landed on the model name “affable-shark” the form said she can proceed to the upload, she then click confirm upload.
- The uploader then create a zip package on the fly, showing an additional button for her to export/download to save the changed model locally, and in the meantime, a progress bar shown indicating the uploading progress.
- After the uploading, the page said “Congratulations! The model has been uploaded, we will now validate the model and you can keep track of the progess here: https://bioimage.io/#/status/affable-shark”.
- She can goto the status page to check the progress, and also received an email with the same information.
- A while later, she got an email said that her model didn’t pass the `dynamic validation` (it’s about running the actually model) and the email brings her to edit model page (an url with token). In the email, she can also go to a github PR link which shows exactly what happened.
- In the model edit page, it looks like the same as the uploading form, except it shows additional status of the model (including errors and message generated by the dynamic validation CI). The error said that the test_input file doesn’t match the input dimension, and she found that she placed the wrong file so she know how to fix it. She then submit again and wait.
- After some minutes, she got an email said the model has bee successfully uploaded. And she go to the model zoo website, saw her model available.

## Notes on the implementation

Suggestion for the implementation (by Wei):

- Use the repo: https://github.com/bioimage-io/bioimageio-uploader (the existing content can be removed)
- Create an independent singe page web app (SPA), using react.js or other framework, to create the form, for read and write js file, we can for example use the jszip library ([example](https://github.com/bioimage-io/bioimage.io/blob/90ccbcf68b9f340da330116a7b2b435b7d3f5e31/src/components/Upload.vue#L574-L575)), for model static validation, we can call another imjoy plugin [here](https://github.com/bioimage-io/bioimage.io/blob/90ccbcf68b9f340da330116a7b2b435b7d3f5e31/src/components/Upload.vue#L815-L818). Later on, we can also implement dynamic validation plugin via ImJoy.
- The SPA will contain tags which will load imjoy-rpc runtime and make it as an ImJoy plugin, see [here](https://github.com/imjoy-team/imjoy-core/blob/master/docs/integration.md#use-your-web-application-inside-imjoy).
- The file will be uploaded to S3 via the BioEngine server (https://ai.imjoy.io, may change later). A demo notebook for Hypha containing the S3 file access part is [here](https://slides.imjoy.io/?slides=https://raw.githubusercontent.com/oeway/slides/master/2022/i2k-2022-hypha-introduction.md#/7), also note that you need to get the user login (see the login part in the notebook) in order to access s3 home folder.
- After uploaded, we will trigger a CI workflow via [workflow dispatch](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch).
    - Copy [the bioimagebot file](https://github.com/bioimage-io/bioimage.io/blob/main/netlify/functions/bioimageiobot.js) to the uploader repo, under `netlify/functions`, change the URL in the file to the repo which we want to trigger, a repo with CI which will do valiation.
    - Create and add a`GITHUB_TOKEN` (with the scope only for workflow dispatch) to the secrets of netlify so the script can actually trigger the workflow
- After running the CI, error or model validation status will be uploaded to S3 in the BioEngine.
- The model status form will render from a fixed URL (containing the model id) for the validation status json file.

The workflow looks like this:

![image](https://github.com/jmetz/bioimage.io/assets/1950756/30d222ba-8ae7-47d6-a93e-be638c6ef8e2)


## MVP

The aim of making the MVP is to allow complete the upload process, so the CI development can already start. It should look like this:

- A SPA with only a drag and drop file field, a button for login (to the BioEngine) and a button for upload
- The user will login first.
- Then he/she can drag and drop a file to the file field, the user can click “upload”
- The uploaded zip file will be placed inside the user’s home folder in the BioEngine
- Now trigger a CI workflow dispatch to let the CI run (see the [here](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch) )

## Questions / Open points

- [x]  I know we discussed a simple Vue/Svelte app - would there be any benefit to trying Rust for this so that local app is possible (~for free ie with no extra dev work)? Not sure yet myself given the features that are being outlined, but it’s a possibility I guess

#Welcome to the bioimage.io wiki!
