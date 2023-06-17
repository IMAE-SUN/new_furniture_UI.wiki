# Furniture Application - GaNaDa (가나다, 가구 나에게 다 맞게)

## Table of Contents
- [Introduction](#introduction)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Introduction
Due to COVID-19, the concept of many 'spaces' has become important. As you spend more time in your space, such as home or office, interior design is receiving a lot of attention to be relaxed in that space. However, the problem is that the tools available to consumers are limited compared to this growth of interest. Famous furniture brands are mainly foreign brands, and they may not be easily obtained in our country, and it is difficult to receive accurate information. In addition, services consisting of only Korean datasets were hard to find. From this point of view, we wanted to create a furniture recommendation application that forms a dataset of domestic furniture. Not only that, but our application receives the user's needs as an image. In other words, you can get recommendations through the atmosphere you want, not through simple filtering like the service on the market. The input image is analyzed and recommended mainly for furniture that matches the image, which can recommend furniture that matches the consumer's existing space as much as possible, and it can help create not only the existing space but also the wannabe space that consumers want. Through this application, consumers who want to buy furniture from domestic furniture brands and decorate the space in the direction they want will be able to get help more comfortably.

<p align="center"><img src="https://github.com/IMAE-SUN/new_furniture_UI/assets/87661298/8b887ed6-69d4-41a3-b18b-9d7f06e80a1a" width="370" height="600"></p>
<p align="center"><img src="https://github.com/IMAE-SUN/new_furniture_UI/assets/87661298/b111e19b-aee6-4b16-b144-27c431cb52b5" width="650" height="300"></p>

## Architecture
There are two pages, the main page, and the other one is a recommended page. On the main page, furniture is listed similar to a basic furniture application, and the type and atmosphere can be determined through filters. In addition, products with likes are displayed at the bottom of the screen to help consumers check the products they were interested in.

We used firebase for as our client database, android studio (java) for application, python for yolo, recommendation algorithm and color/mood calculation

<p align="center"><img src="https://github.com/IMAE-SUN/new_furniture_UI/assets/87661298/b667cc81-a171-4324-80a2-c2d5b9991502" width="650" height="550"></p>

## Demo
[https://github.com/IMAE-SUN/new_furniture_UI/wiki/Demo](https://github.com/IMAE-SUN/new_furniture_UI/wiki/Demo)

## Dataset
Crawling from [다나와 (Danawa)](https://www.danawa.com/?src=adwords&kw=GA0000020&gad=1&gclid=CjwKCAjwkLCkBhA9EiwAka9QRoHFsRHJSFaHoWDGn1umnGsqNOXSrjLicH5POi4CQTY7j5qF-1VE4xoC-BcQAvD_BwE)

## Installation
To install the project, follow these steps:

1. Clone the repository: `git clone https://github.com/your-username/your-project.git`
2. Change to the project directory: `cd your-project`
3. Install dependencies: `npm install`
4. Configure the project: (Provide specific configuration steps, if any)

## Usage
To use the project, perform the following steps:

1. Start the server: `npm start`
2. Open your browser and navigate to `http://localhost:3000` (or any other relevant URL)
3. (Include any additional usage instructions or examples)

## Contributing



We welcome contributions from the community. To contribute to the project, follow these guidelines:

1. Fork the repository.
2. Create a new branch: `git checkout -b feature/your-feature`
3. Make your changes and commit them: `git commit -m "Add your feature"`
4. Push your changes to your forked repository: `git push origin feature/your-feature`
5. Open a pull request on the main repository, describing your changes and their purpose.

Please ensure that you adhere to our [code of conduct](link-to-code-of-conduct) during the contribution process.

## License
The project is licensed under the [MIT License](link-to-license-file). Please review the license file for detailed terms and conditions.
