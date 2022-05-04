# Goals
1. To create a survey form in Yoldot website for collecting data based on womens experience with giving birth in several hospital in Israel or by assisted homebirth.
2. Get the foundation of the future apps functionality.
3. Once data is collected, run a software for handling the data.

# Documentation
* [_SRD_](https://github.com/elch89/Yoldot-App/blob/master/%D7%90%D7%A4%D7%99%D7%95%D7%9F_%D7%99%D7%95%D7%9C%D7%93%D7%95%D7%AA.pdf)

# Summery
* The form was created at [_**www.yoldot.leidaraka.co.il/יולדות-מדרגות/**_](https://www.yoldot.leidaraka.co.il/%D7%99%D7%95%D7%9C%D7%93%D7%95%D7%AA-%D7%9E%D7%93%D7%A8%D7%92%D7%95%D7%AA/), using a WordPress plugin called WPForms.
   * At first a Pilot version was published to a small group, giving us feedback for making the form as desired for the wide public.
   * Once survey went public, we received more than 600 entries in one week allowing us to collect enough data to start with.
   * Using clients Facebook page and community got us **survey participents** .
   * Many changes to form questions an structure were made during development, using participents feedback.
* A software was created for data mining, analyze, visualize and present data.
   * In the Pilot stages Googles Spreadsheets was used to analyze data using the formula designd by the clients analyst.
   * A program was written using **Python3** for analyzing data and generating ratings, that will be provided on apps release.

# Retrospective
This stage was very important for further development and is kind of part of Iteration 0. It allowed us to plan the app better and mostly the **ratings** and **survey** parts of it.

Implementation changes were made, due to time and lack of a user interface specialist, I have decided to work with React Native framework instead of native development. Further more it has been agreed that the UI/UX can be done by the programmer (me), using the website design as a guideline for this app.


# Process, Methods & Tools
* Visual Studio code
* Python 3 - data analyzing
* React Native - framework
* NodeJS - local development server
* Expo development tools

Next iteration is [here](https://github.com/elch89/Yoldot-App/wiki/Iteration-0---ZFR)