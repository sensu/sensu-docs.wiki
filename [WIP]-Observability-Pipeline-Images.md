Images created using Lucidchart:
- observability-pipeline https://app.lucidchart.com/invitations/accept/35b37027-88c1-4b10-bd7a-a554ade58d05
- observability-pipeline-obs-pipeline-page https://app.lucidchart.com/invitations/accept/0eabdb9f-bdc4-42cc-b728-7ffe180cdd0b
- observability-pipeline-section-base https://app.lucidchart.com/invitations/accept/97373ced-eaaf-4198-adfc-c99e938f37dd
- observability-pipeline-agent-backend https://app.lucidchart.com/invitations/accept/783b47c9-4af8-4879-a7e1-46cc250bc3ec
- observability-pipeline-entities https://app.lucidchart.com/invitations/accept/481a017a-589a-4e43-b80a-abcb7c93a436
- observability-pipeline-checks-events https://app.lucidchart.com/invitations/accept/dff94f24-1224-41ba-afb5-d93e2b931fe5
- observability-pipeline-filter https://app.lucidchart.com/invitations/accept/80d5d5fd-2fef-46ed-b4a2-e75f4f08d250
- observability-pipeline-transform https://app.lucidchart.com/invitations/accept/aee35efc-a40c-44dd-80f4-9be4d6fbb9e7
- observability-pipeline-process https://app.lucidchart.com/invitations/accept/77921c26-a633-4c38-b39d-9442a6d3a5c5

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