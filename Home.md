Welcome to the SolarEdge_Web_tracker wiki!

This is a personal project to provide better and more detailed statistics than the native SolarEdge application provides. Advantages are:
* This app always displays two days of tracking, so the Y-axis does not travel as much through the day as the sun / power comes up.
* Self-consumption is reconstructed from the inverter data, after it was withdrawn from the native SolarEdge app over the last year.
* Battery tracking is more detailed than the native app.
* A wider array of summaries are given at the top of the page, to provide improved detail.
* Graphing color selections may be regarded as superior by some(!)

Disadvantages are:
* The displayed time range is set at two days, though you can go back in time to other pairs of days by setting a days-back form.
* The graphing is not always perfectly in sync, since the main solar graph and some others are reconstructed from data from >1 API source, which have different time intervals. It turns out that SolarEdge does not use its own API for its native site, but uses entirely different resources.
* Battery is required, since I have not had much interest in accommodating battery-less installations.
* The inverter graph is a bit complex, based on the available API data, showing "inverter power" as positive when incoming solar is being exported, but also positive when the battery is discharging.
* Refresh by refreshing the browser page manually. This is partially to avoid the limit of 300 transactions per day stipulated at the API.

