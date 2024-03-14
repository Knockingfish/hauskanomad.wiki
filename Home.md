Welcome to the hauskanomad wiki!


#### Basic project structure
- The component structure is relatively flat, with empty pages acting as containers to generally specific, occasionally general components.
	* Some "pages" do contain logic, generally related to functionality requiring multiple components to work together. Very often in the form of prop objects.
- The routing is achieved very simply in the App.js using react-dom-router.
```
.
├── App.js
├── App.test.js
├── fonts
│   ├── InterVariable-Italic.ttf
│   └── InterVariable.ttf
├── index.css
├── index.html
├── index.js
├── pages
│   ├── about
│   │   ├── AboutUs.js
│   │   ├── AboutUs.module.css
│   │   └── assets
│   │       └── staff_picture.png
│   ├── authentification
│   │   ├── Auth.module.css
│   │   ├── components
│   │   │   ├── Account.module.css
│   │   │   ├── LoginForm.js
│   │   │   └── RegistrationForm.js
│   │   ├── Login.js
│   │   ├── Register.js
│   │   ├── VerifiedPage.js
│   │   └── VerifiedPage.module.css
│   ├── destination
│   │   ├── australia.js
│   │   ├── brazil.js
│   │   ├── china.js
│   │   ├── components
│   │   │   ├── BookingForm.js
│   │   │   ├── BookingForm.module.css
│   │   │   ├── BookingInfo.js
│   │   │   ├── BookingInfo.module.css
│   │   │   ├── DescriptionComponent.js
│   │   │   ├── DescriptionComponent.module.css
│   │   │   ├── ImageComponent.js
│   │   │   └── ImageComponent.module.css
│   │   ├── cuba.js
│   │   ├── DestinationPage.module.css
│   │   ├── egypt.js
│   │   ├── france.js
│   │   ├── germany.js
│   │   ├── hawaii.js
│   │   ├── india.js
│   │   ├── indonesia.js
│   │   ├── japan.js
│   │   ├── lapland.js
│   │   ├── mexico.js
│   │   ├── morocco.js
│   │   ├── newyork.js
│   │   ├── newzealand.js
│   │   ├── nigeria.js
│   │   ├── peru.js
│   │   ├── philippines.js
│   │   ├── quebec.js
│   │   ├── sanfrancisco.js
│   │   ├── southafrica.js
│   │   ├── thailand.js
│   │   └── uk.js
│   ├── global
│   │   ├── CustomFooter.js
│   │   ├── CustomFooter.module.css
│   │   ├── CustomHeader.js
│   │   ├── CustomHeader.module.css
│   │   ├── DarkModeContext.js
│   │   ├── HauskaNomadLogo.png
│   │   ├── Rule.js
│   │   └── Rule.module.css
│   ├── home
│   │   ├── components
│   │   │   ├── DestinationCard.js
│   │   │   ├── DestinationCard.module.css
│   │   │   ├── initialImages.json
│   │   │   ├── NewsletterSubscription.js
│   │   │   ├── NewsletterSubscription.module.css
│   │   │   ├── SearchBar.js
│   │   │   ├── SearchBar.module.css
│   │   │   ├── Slideshow.js
│   │   │   └── Slideshow.module.css
│   │   ├── destinations.json
│   │   ├── Home.js
│   │   └── Home.module.css
│   └── profile
│       ├── components
│       │   ├── ProfilePage2.module.css
│       │   └── ReservationManagement.js
│       ├── ProfilePage.js
│       └── ProfilePage.module.css
├── reportWebVitals.js
└── setupTests.js
```

#### Project Goal

There were a few notable goals held while developing this project. In no particular order, they are listed below:
* Develop a functional (at some level) travel website.
* Learn project management and collaborative development practices.
* Learn, basically from nothing, backend and or full-stack development. The team however had prior experience with frontend development in particular.

#### Links to documentation on the other parts of the project
* [API Documentation](https://github.com/Knockingfish/hauskanomad/wiki/API-Documentation)
* [Schema Documentation](https://github.com/Knockingfish/hauskanomad/wiki/Database-Schema)
* [Deployment](https://github.com/Knockingfish/hauskanomad/wiki/Deployment)
* [Technology Overview](https://github.com/Knockingfish/hauskanomad/wiki/Technology-Overview)