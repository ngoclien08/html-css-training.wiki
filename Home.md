# Mobile-first và Desktop-first
## Definition:
1. Mobile-first
Mobile-first is a web design approach that starts with mobile devices and then expands to larger screens. This method prioritizes the user experience on mobile devices first.

2. Desktop-first
Desktop-first is the opposite approach, beginning the design for desktop devices and then scaling down for mobile devices. This method is often applied to projects where the primary user base uses desktop computers.

## Specification:
1. Mobile-first
- Mobile-first starts with designs for mobile devices and then expands to larger sizes. This means you will apply CSS rules for small screens first, and then use media queries to adjust for larger devices.
- Use media queries from small to large (from mobile to desktop), for example
@media (min-width: 768px) /* Quy tắc cho tablet và desktop */ 
@media (min-width: 1024px) /* Quy tắc cho desktop lớn */ 
- Page Load Optimization:
Content is lighter and images are optimized for fast loading on mobile networks. Reducing file sizes and using compressed image formats is crucial.
- User Experience:
Focus on simplifying the interface and navigation. Elements like larger buttons and reasonable spacing between components help users interact easily on small screens.

2. Desktop-first
- Desktop-First Desktop-first begins with designs for large screens. Layouts are developed first for desktops, and then scaled down for smaller devices using media queries.
- Use media queries from large to small (from desktop to mobile), for example:
@media (max-width: 767px) /*Quy tắc cho di động /*
@media (max-width: 1024px) /* Quy tắc cho tablet */ 
- Rich Content:
The design may include more images, videos, and richer content due to the larger screen space. This can lead to loading more resources, which may affect page loading speed on mobile devices.
- User Experience:
The interface can be more complex with many options and information, which may make it difficult for mobile users to interact if not optimized.
- Adapting to Mobile:
When transitioning to smaller devices, elements may need to be hidden or adjusted to fit the limited space. This may require more adjustments during the development process.

## Example:
1. Mobile-first

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mobile-First Example</title>
    <style>
        body {
            font-size: 14px;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
        }

        @media (min-width: 768px) {
            body {
                font-size: 16px;
                background-color: #ffffff;
            }
        }
    </style>
</head>
<body>
    <h1>Starting with Mobile-First</h1>
    <p>A web design methodology that starts with the mobile version before expanding to larger screen sizes</p>
</body>
</html>

2. Desktop-first


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desktop-First</title>
    <style>
        body {
            font-size: 16px;
            background-color: #ffffff;
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
        }

        @media (max-width: 767px) {
            body {
                font-size: 14px;
                background-color: #f0f0f0;
            }
        }
    </style>
</head>
<body>
    <h1>Starting with Desktop-First</h1>
    <p>A web design methodology that prioritizes the desktop version before adapting it for smaller screens</p>
</body>
</html>

















