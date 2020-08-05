Images created using Lucidchart:
- observability-pipeline https://app.lucidchart.com/invitations/accept/35b37027-88c1-4b10-bd7a-a554ade58d05
- observability-pipeline-section-base https://app.lucidchart.com/invitations/accept/52ac2837-f74a-4469-9dbc-ccc5ecfcfb7e
- observability-pipeline-agent https://app.lucidchart.com/invitations/accept/08781509-e254-4975-b1c2-a1f8d388d297
- observability-pipeline-backend https://app.lucidchart.com/invitations/accept/1ac5d0c9-8c70-4424-be3c-bdca6aa42d52
- observability-pipeline-entity https://app.lucidchart.com/invitations/accept/d8de1c8b-d708-4621-b465-6aebcd589574
- observability-pipeline-checks https://app.lucidchart.com/invitations/accept/ed5b99fd-0ac4-433b-8138-c46e44f7f52f
- observability-pipeline-filter https://app.lucidchart.com/invitations/accept/d28025c1-05f6-440d-a1a1-9d8cf43b1cd2
- observability-pipeline-transform https://app.lucidchart.com/invitations/accept/00b51b39-652e-41ee-b6a6-7f41ebc8fc0e
- observability-pipeline-process https://app.lucidchart.com/invitations/accept/d8f0dc1a-4b5f-4583-8fed-80c62637bcad

Add green outline 10px for individual shapes. Use green shade pre-loaded in Lucidchart --> need to get hex/rgb code for this shade

Use relative links in images.

- File > Export > SVG
- Options: File Format = SVG and Crop = Crop to Content
- Click Download
- Copy SVG files into sensu-go/static/images
- Open SVG files in text editor
- Replace `width="1380.42" height="404.01"` with `viewBox="0 0 1400 405" preserveAspectRatio="xMidYMid meet"` to scale the SVG to the available space and resize responsively
- Replace `http://` with `/` or remove `http://` altogether to create relative links
- Add code comment just inside the </svg> tag that includes the link to the source image in Lucidchart
- Save all updates to the SVG file
- Copy all code in the SVG file and paste as inline code in the markdown content file where you want the image to appear 