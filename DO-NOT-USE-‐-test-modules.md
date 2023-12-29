- [Notes for Module Creators](#module-creators)
- [Module List](#module-list) organized into categories
  - [Development / Core MagicMirror²](#development--core-magicmirror²)
  - [Finance](#finance)
  - [News / Information](#news--information)
  - [Transport / Travel](#transport--travel)
  - [Voice Control](#voice-control)
  - [Weather](#weather)
  - [Religion](#religion)
  - [Sports](#sports)
  - [Utility / IOT / 3rd Party / Integration](#utility--iot--3rd-party--integration)
  - [Entertainment / Misc](#entertainment--misc)
  - [Health](#health)
  - [Education](#education)
- [Outdated Modules](#outdated-modules)

### Module Creators

There is always a need for more modules. Check out the [forum](https://forum.magicmirror.builders/category/9/requests) to see what people are requesting.

If you have created an module, feel free to edit this page and add your module to the list.

### General Advice

As **MagicMirror² is a fantastic project that is highly connected with aesthetics**, it is surprising to see how few module developers actually bother to put a screenshot on their README pages. As MM has gained huge popularity, so has the number of available modules. For new users and developers alike, it is very time consuming to navigate around the various repositories in order to find out what exactly a certain module does, how it looks and what it depends on. Unfortunately, more often than not, this information is rarely available nor easily obtained without having to install it.

Therefore, **we highly recommend you to include the following information in your README file.**

- A high quality screenshot of your working module.
- A short, one sentence, clear description what it does.
- What external APIs it depend on, including web links to those
- Whether the API/request require a key and the user limitations of those. (Is it free?)
- What is the current development status (WIP, completed, maintained or abandoned).

Surely this also help you get better recognition and feedback for your work.

## Create your own module

If you want to build your own modules, check out the [MagicMirror² Module Development Documentation](https://docs.magicmirror.builders/development/introduction.html). When you're done, just edit this page and add your module to the list!

Don't forget to present your module in the [forum](https://forum.magicmirror.builders/category/5/modules).

## Module List

The following modules are maintained by their respective authors.

[Here](https://kristjanesperanto.github.io/MagicMirror-3rd-Party-Modules/) you can find an unofficial list based on this official list, but supplemented with screenshots and a search function.

### Development / Core MagicMirror²

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MagicMirror-Module-Template](https://github.com/roramirez/MagicMirror-Module-Template) |roramirez |Module to help developers to start building their own modules for the MagicMirror². |
|[mmpm](https://github.com/Bee-Mar/mmpm) |[Bee-Mar](https://github.com/Bee-Mar) |An unofficial MagicMirror² 3rd Party Package Manager. Automates searching, installation, removal, updating, and upgrading of MagicMirror² modules. |
|[MMM-AutoDimmer](https://github.com/Fifteen15Studios/MMM-AutoDimmer) |[Fifteen15Studios](https://github.com/Fifteen15Studios) |Set 1 or more schedules to dim and brighten your screen at specific times. |
|[MMM-BurnIn](https://github.com/werthdavid/MMM-BurnIn) |[werthdavid](https://github.com/werthdavid) |A module that flickers the whole screen to prevent a burn-in effect on your display. |
|[MMM-Button](https://github.com/ptrbld/MMM-Button) |[PtrBld](https://github.com/ptrbld) |Use a button to hide or show different modules via a broadcast message. |
|[MMM-Buttons](https://github.com/MarcLandis/MMM-Buttons) |[MarcLandis](https://github.com/MarcLandis) |More complicated, but also more powerful: multiple buttons, configurable notifications, different actions on short and long press. |
|[MMM-Carousel](https://github.com/shbatm/MMM-Carousel) |[shbatm](https://github.com/shbatm) |Rotate modules, to save space on screen. |
|[MMM-connection-status](https://github.com/sheyabernstein/MMM-connection-status) |SheyaBernstein |Display internet connection status. |
|[cookiecutter-magic-mirror-module](https://github.com/xadamxk/cookiecutter-magic-mirror-module) |[xadamxk](https://github.com/xadamxk) |CookieCutter template for generating MagicMirror² modules. |
|[MMM-CustomElementTime](https://github.com/MMRIZE/MMM-CustomElementTime) |MMRIZE |Custom element `mm-time` launcher. |
|[MMM-Dynamic-Modules](https://github.com/Toreke/MMM-Dynamic-Modules) |Toreke |Change positions of modules. |
|[MMM-FF-code-injector](https://github.com/shin10/MMM-FF-code-injector) |shin10 |Multi purpose module to inject code and mess around with your mirror without developing a complete new module. |
|[MMM-Flick-Gestures](https://github.com/jancalve/MMM-flick-gestures) |jancalve |Detecting 3D gesture with GestIC Sensor (MGC3130). |
|[MMM-Gestures](https://github.com/thobach/MMM-Gestures) |thobach |Allows gesture control of compliments (only show when stepping in front of mirror), newsfeed (wave left / right, up for full-screen) and pages with two types of infrared sensors. Gestures can be up, down, left, right, far and close movements of the hand in front of a gesture sensor (APDS-9960) and present and away gestures in front of an IR distance sensor (GP2Y0A21YK). |
|[MMM-Gitlab-MergeRequests](https://github.com/jkschoen/MMM-Gitlab-MergeRequests) |jkschoen |Displays merge requests from gitlab and their status. |
|[MMM-GitHub-Monitor](https://github.com/fpfuetsch/MMM-GitHub-Monitor) |fpfuetsch |Displays GitHub repository information. |
|[MMM-GitHub-Notifications](https://github.com/ByteExceptionM/MMM-GitHub-Notifications) |[ByteException_](https://github.com/ByteExceptionM) |Displays clickable GitHub notifications. |
|[MMM-Glance](https://github.com/tttooommm56/MMM-Glance) |tttooommm56 |Show specific module(s) and hide others for a some time by notification or command. |
|[MMM-GroveGestures](https://github.com/MMRIZE/MMM-GroveGestures) |MMRIZE |Detecting 3D gesture with GroveGesture Sensor(PAJ7620u2). |
|[MMM-HTMLSnippet](https://github.com/ulrichwisser/MMM-HTMLSnippet) |ulrichwisser |Module to include arbitrary HTML snippets in an iframe (script tags work). |
|[MMM-JokeAPI](https://github.com/Kreshnik/MMM-JokeAPI) |[Kreshnik](https://github.com/Kreshnik) |Module that shows jokes from the JokeAPI. |
|[MMM-LogExt](https://github.com/MMRIZE/MMM-LogExt) |MMRIZE |Deliver the logs from Frontend to Backend and more features. |
|[MMM-Logging](https://github.com/shbatm/MMM-Logging) |shbatm |More details and customization for MM's Node.js console logs. |
|[MMM-Markdown](https://github.com/wmawhinney1990/MMM-Markdown) |[wmawhinney1990](https://github.com/wmawhinney1990) |Render markdown files on your MagicMirror². |
|[MMM-ModuleMonkeyPatch](https://github.com/MMRIZE/MMM-ModuleMonkeyPatch) |MMRIZE |On running-time monkey patch for other module. |
|[MMM-ModuleScheduler](https://github.com/ianperrin/MMM-ModuleScheduler) |ianperrin |Create schedules to control when other modules are shown, hidden or dimmed and to send notifications to other modules. |
|[MMM-ModuleToggleButton](https://github.com/balassy/MMM-ModuleToggleButton) |[balassy](https://github.com/balassy) |Shows or hides other modules when a momentary push button is pressed. Useful for development and maintenance after the module is deployed. |
|[MMM-Navigate](https://github.com/Ax-LED/MMM-Navigate) |AxLED |Connect a rotary encoder to MagicMirror² and use it for navigation inside of MagicMirror². |
|[MMM-NetworkConnection](https://github.com/slametps/MMM-NetworkConnection) |[Slamet PS](https://github.com/slametps) |Display network connection status (ping, download speed, upload speed). |
|[MMM-network-signal](https://github.com/PoOwAa/MMM-network-signal) |PoOwAa |Display a solid wifi logo as network signal based on ping speed. |
|[MMM-NotificationTrigger](https://github.com/MMRIZE/MMM-NotificationTrigger) |MMRIZE |MMM-NotificationTrigger is a simple notification relay which can convert notifications from TRIGGER_NOTIFICATION to FIRE_NOTIFICATION. |
|[MMM-OnScreenMenu](https://github.com/shbatm/MMM-OnScreenMenu) |shbatm |Simple On-Screen Menu for controlling the MagicMirror². |
|[MMM-pages](https://github.com/edward-shen/MMM-pages) |edward-shen |A module that allows you to rotate out pages of modules. |
|[MMM-Pages-Screencast](https://github.com/jboucly/MMM-Pages-Screencast) |[jboucly](https://github.com/jboucly) |Interface module between [MMM-pages](https://github.com/edward-shen/MMM-pages) and [MMM-Screencast](https://github.com/kevinatown/MMM-Screencast). Module to automatically change page when a video is cast on the MagicMirror². |
|[MMM-page-indicator](https://github.com/edward-shen/MMM-page-indicator) |edward-shen |A helper module to display what page you're on. Intended to be used with other modules that rotate out modules. |
|[MMM-Page-Pusher](https://github.com/zerosamski/MMM-Page-Pusher) |zerosamski |A module that uses 2 HCSR04 sensors to enable switching between pages by making a push gesture. |
|[MMM-Page-Selector](https://github.com/Veldrovive/MMM-Page-Selector) |Veldrovive |Configure location and visibity of modules on defined pages. |
|[MMM-ProfileSwitcher](https://github.com/tosti007/MMM-ProfileSwitcher) |toasti007 |This Module adds the ability to have different layouts for different profiles. |
|[MMM-ProfileControl](https://github.com/Tom-Hirschberger/MMM-ProfileControl) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Indicator module for MMM-ProfileSwitcher. |
|[MMM-RaiderIO](https://github.com/jwcnewton/MMM-RaiderIO) |jwcnewton |Module that displays Raider IO score for multiple characters over any realms or regions. |
|[MMM-Remote-Control-Repository](https://github.com/MMRIZE/MMM-Remote-Control-Repository) |MMRIZE |Plugin for `MMM-Remote-Control` to update installable modules automatically. |
|[MMM-Remote-Control](https://github.com/Jopyth/MMM-Remote-Control) |Jopyth |Cleanly shutdown (or reboot) your mirror, edit which modules are shown on your mirror and turn your monitor off and on from a simple website, i.e. from your smartphone. |
|[MM-Remote](https://github.com/Klettner/MM-Remote) |[Klettner](https://github.com/Klettner) |Android 📱 and Windows-desktop 💻 app to control your MagicMirror² remotely. (Shutdown, reboot, toggle monitor on/off, change brightness of monitor, custom-commands, etc.). |
|[MMM-Scenes2](https://github.com/MMRIZE/MMM-Scenes2) |MMRIZE |Module to change screen scenes by time and order with ANIMATION EFFECT. Successor of MMM-Scenes since MM 2.25 (AnimateCSS is introduced). |
|[MMM-SendNotificationButton](https://github.com/ralberth/MMM-SendNotificationButton) |ralberth |Web form to send arbitrary messages via `this.sendNotification()`. |
|[MMM-Simple-Swiper](https://github.com/Bee-Mar/MMM-Simple-Swiper) |Bee-Mar; OttoJuba |Simple, multi-threaded interface for HC-SR04 ultra sonic sensors to be used with MMM-pages. |
|[MMM-SmartTouch](https://github.com/EbenKouao/MMM-SmartTouch) |[EbenKouao](https://github.com/EbenKouao) |This module allows you to transform your MagicMirror² into a touchscreen interactive experience. This includes hiding all modules (Standby Mode) and Side Menu Option to shutdown your mirror via MagicMirror² UI. |
|[MMM-Tabulator](https://github.com/E3V3A/MMM-Tabulator) |[E:V:A](https://github.com/E3V3A) |A Demo module for using [Tabulator](https://tabulator.info) to directly parse JSON/XML into MM DHTML tables. |
|[MMM-ViewNotifications](https://github.com/glitch452/MMM-ViewNotifications) |glitch452|Display a list of notifications that have been broadcast to all the modules. |
|[MMM-MagicMover](https://github.com/Lavve/MMM-MagicMover) |Lavve|Prevent screen burn-in on your MagicMirror². |
|[MMM-ProxyImage](https://github.com/daxiang28/MMM-ProxyImage) |[daxiang28](https://github.com/daxiang28) |Display basic auth images through a simple Express proxy. |
|[MMM-PersonalConfig-Template](https://github.com/CFenner/MMM-PersonalConfig-Template) |CFenner |Module to version your personal config in a separate repository. |

### Finance

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-AVStock](https://github.com/lavolp3/MMM-AVStock) |lavolp3 |Display stock prices and charts using Yahoo Finance API. |
|[MMM-bitcoin](https://github.com/valmassoi/MMM-bitcoin) |valmassoi |Display bitcoin ticker price. |
|[MMM-bitcoin-portfolio](https://github.com/jeroenpeters1986/MMM-bitcoin-portfolio) |[jeroenpeters1986](https://github.com/jeroenpeters1986) |Display bitcoin ticket price + worth of your own wallet/portfolio. |
|[MMM-NFTcollections](https://github.com/TemianMihai/MMM-NFTcollections) |TemianMihai |Display details about a NFT collection. |
|[MMM-bunq](https://github.com/choffmann/MMM-bunq) |[choffmann](https://github.com/choffmann) |Display your bunq account balance. |
|[MMM-Coinbase](https://github.com/mlbonniec/MMM-Coinbase) |[mlbonniec](https://github.com/mlbonniec) |Display your Bitcoin Coinbase balance. |
|[MMM-CoinMarketCap](https://github.com/glitch452/MMM-CoinMarketCap) |glitch452|Display cryptocurrency information from the Coin Market Cap website. Ticker Price, Logos, Sparkline Graphs, etc. |
|[coinsquaremodule](https://github.com/marcomerens/coinsquaremodule) |marcomerens |Displays cryptocurreency values and trends in different currencies based of COINSQUARE. |
|[MMM-cryptocurrency](https://github.com/matteodanelli/MMM-cryptocurrency) |matteodanelli |Display cryptocurrencies ticker price, with graphs and changes over time. |
|[MMM-CurrencyArg](https://github.com/consus2903/MMM-CurrencyArg) |consus2903 |Display the dollar price in real time. |
|[MMM-ethereum](https://github.com/hansman84/MMM-ethereum) |hansman84 |Display ethereum ticker. |
|[MMM-Ethermine](https://github.com/AjaxCarroway/MMM-ethermine) |AjaxCarroway |Displays Ethereum miner rig statistics for miners on the ethermine.org mining pool. |
|[MMM-FearAndGreedIndex](https://github.com/Pip1405/MMM-FearAndGreedIndex) |Pip1405 |Displays color-coded Fear & Greed Index Values from CNBC for Stocks and from Alternative.me for Crypto. |
|[mmm-helium-wallet](https://github.com/hayseedbyte/mmm-helium-wallet) |[hayseedbyte](https://github.com/hayseedbyte) |Display your helium wallet balance and value (in your chosen currency) on your mirror. |
|[MMM-Jast](https://github.com/jalibu/MMM-Jast) |[Jalibu](https://github.com/jalibu) | A simple but powerful vertical, horizontal or static stock ticker based on Yahoo's finance API. Supports international stocks, crypto currencies and index symbols. No API key required. |
|[MMM-NiceHash](https://github.com/mlbonniec/MMM-NiceHash) |[mlbonniec](https://github.com/mlbonniec) |Display your NiceHash projected income and rigs highest temperature. |
|[MMM-Nordic-Electrical-Spot-Prices](https://github.com/cSharpBastard/mmm-nordic-electrical-spot-prices) |[cSharpBastard](https://github.com/cSharpBastard) |Display current electrical spot prices in northen Europe (also works in Germany). |
|[MMM-PreciousMetals](https://github.com/Fifteen15Studios/MMM-PreciousMetals) |[Fifteen15Studios](https://github.com/Fifteen15Studios) |Displays prices of select precious metals and commodities, like gold and silver. Retrieves information from API provided by [api.metals.live](https://api.metals.live). |
|[MMM-Questrade](https://github.com/Daniel1145/MMM-Questrade) |Daniel1145 |Displays your Questrade positions. |
|[MMM-SingleStock](https://github.com/balassy/MMM-SingleStock) |[balassy](https://github.com/balassy) |Displays the stock price of a single company without any fancy animation. |
|[MMM-Stock](https://github.com/hakanmhmd/MMM-Stock) |hakanmhmd |Displays current stock prices of companies using YAHOO FINANCE API. |
|[MMM-stocks](https://github.com/elaniobro/mmm-stocks) |elaniobro |Display a scrolling stocks ticker. |
|[mmm-uah-currency](https://github.com/wzooff/mmm-uah-currency) |wzooff |Display UAH currency from bank.gov.ua. |
|[MMM-YNAB](https://github.com/thesoftwarejedi/MMM-YNAB) |[thesoftwarejedi](https://github.com/thesoftwarejedi) |Displays categories of your choosing from your YNAB budget. |
|[MMM-Sbanken](https://github.com/reidarw/MMM-Sbanken) |[reidarw](https://github.com/reidarw) |Displaying transactions and account balance from Sbanken (Norway). |
|[MMM-Binance](https://github.com/brssaricicek/MMM-Binance) |[brssaricicek](https://github.com/brssaricicek) |Display cryptocurrency information from the Binance website. |

### News / Information

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-air-raid-monitor-ua](https://github.com/PavlenkoM/MMM-air-raid-monitor-ua) |[PavlenkoM](https://github.com/PavlenkoM) |This module shows the current status of air raid sirens in Ukraine. |
|[MMM-CalendarTodayTomorrow](https://github.com/qunu/MMM-CalendarTodayTomorrow) |[Qunu](https://github.com/qunu) |This calendar module functions the same as the default calendar app, but it only displays Today and Tomorrows events. |
|[MMM-CrisisInformationSweden](https://github.com/boghammar/MMM-CrisisInformationSweden) |boghammar |News feed from the **Swedish** Government Crisis Information (Krisinformation.se). |
|[MMM-CyberSecurityNews](https://github.com/gueguet/MMM-CyberSecurityNews) |[gueguet](https://github.com/gueguet) |This module allows you to display the last news about CyberSecurity. |
|[MMM-EarthquakeMonitor](https://github.com/rcollie/MMM-EarthquakeMonitor) |rcollie |This module allows you to display global earthquake data from the USGS. |
|[MMM-Ecosia-Tree-Counter](https://github.com/rehne/MMM-Ecosia-Tree-Counter) |rehne |Displays the tree counter from [Ecosia](https://ecosia.org). |
|[MMM-Ecowatt](https://github.com/tttooommm56/MMM-Ecowatt) |[tttooommm56](https://github.com/tttooommm56) |Graphical and textual informations from [Ecowatt](https://www.monecowatt.fr). |
|[MMM-Ethos](https://github.com/Helpi90/MMM-Ethos) |Helpi90 |Displays the rig infos from [Ethos API](http://ethosdistro.com). |
|[MMM-FlagRise](https://github.com/ItsMeBrille/MMM-FlagRise) |[ItsMeBrille](https://github.com/ItsMeBrille) | A module to raise an image of a flag according to national flag rules. (Norwegian rules) Fetches sunrise and sunset times using [Steder-API](https://steder-api.no). |
|[MMM-Flatastic](https://github.com/joschi27/MMM-Flatastic) |joschi27 |Displays information from the [flatastic](https://www.flatastic-app.com) commune management app. |
|[MMM-FrenchHoroscope](https://github.com/Amand-M/MMM-FrenchHoroscope) |Amand-M |Show your horoscope of the day, the week or the month on your MagicMirror². Currently only in French. |
|[MMM-GoogleCalendar](https://github.com/randomBrainstormer/MMM-GoogleCalendar) |[randomBrainstormer](https://github.com/randomBrainstormer) |Get your Google Calendars in the shape of MagicMirror's default calendar. |
|[MMM-HLTV](https://github.com/Helpi90/MMM-HLTV) |Helpi90 |Module which will show CS:GO matches provided by HLTV. |
|[JIR-Tarifa-luz](https://github.com/jirsis/JIR-tarifa-luz) |[jirsis](https://github.com/jirsis) |This module shows the different ranges of electricity prices in Spain during the day. |
|[MMM-LesJoiesDuCode](https://github.com/Tomadelostacos/MMM-LesJoiesDuCode) |Tomadelostacos |Displays the last post from Les Joies Du Code, or TheCodingLove (The english version). |
|[MMM-LeagueOfLegends](https://github.com/JulianEgbert/MMM-LeagueOfLegends) |Julian |Displays your rank in League Of Legends, as well as a match history of your recent games. |
|[MMM-LoadShedding](https://github.com/qunu/MMM-LoadShedding) |[Qunu](https://github.com/qunu) |Display the expected power cut periods throughout the day. |
|[MMM-NewsAPI](https://github.com/mumblebaj/MMM-NewsAPI) |[mumblebaj](https://github.com/mumblebaj) |Module to to get news from [newsapi.org](https://newsapi.org). |
|[MMM-News-QR](https://github.com/nischi/MMM-News-QR) |Nischi |Add a QR Code with the link to the showing Newsfeed (Default Newsfeed Module). |
|[MMM-NINA](https://github.com/jalibu/MMM-NINA) |[Jalibu](https://github.com/Jalibu) |Client implementation for German NINA Warn API. Supports alerts of KatWarn, Biwapp and Mowas. |
|[MMM-Oelpreise](https://github.com/eckonator/MMM-Oelpreise) |[Eckonator](https://github.com/eckonator) |The module displays oil prices for the current year based on Chart.js and the API of heizoel24.de. |
|[MMM-OpeningHours](https://github.com/Menturan/MMM-OpeningHours) |[Menturan](https://github.com/Menturan) |Module that displays places opening hours. |
|[MMM-OnThisDay](https://github.com/nkl-kst/MMM-OnThisDay) |[nkl-kst](https://github.com/nkl-kst) |Display historical events from Wikipedia based on the current date. |
|[MMM-OnThisDayWikiApi](https://github.com/slugmuffin/MMM-OnThisDayWikiApi) |[slugmuffin](https://github.com/slugmuffin) |Display historical events from Wikipedia based on the current date using the Wikimedia API. Can display as list or newsfeed style. |
|[MMM-PlaceInfo](https://github.com/njwilliams/MMM-PlaceInfo) |njwilliams |Displays brief information (flag, weather, exchange rate) about multiple locations at once. |
|[MMM-Pelletpreise](https://github.com/eckonator/MMM-Pelletpreise) |[Eckonator](https://github.com/eckonator) |The module displays pellet prices for the current year based on Chart.js and the API of heizpellets24.de. |
|[MMM-Reddit-News-Ticker](https://github.com/hayseedbyte/MMM-Reddit-News-Ticker) |[hayseedbyte](https://github.com/hayseedbyte) |Horizontal scrolling news ticker using reddit r/news titles to avoid clickbait. |
|[MMM-Russianwarship](https://github.com/uncleLem/MMM-Russianwarship) |[uncleLem](https://github.com/uncleLem) |The total losses of the russian occupier since the full-scale invasion in Ukraine, per General Staff of the Armed Forces of Ukraine. |
|[MMM-TiHimawari8Earth](https://github.com/zhouxichun/MMM-TiHimawari8Earth) |[Zhouxichun](https://github.com/zhouxichun) |Fetch earth live image form Himawari #8 geostationary satellite and display images on screen. |
|[MMM-WeeklySchedule](https://github.com/pinsdorf/MMM-WeeklySchedule) |pinsdorf |Display weekly recurring timetables such as class schedules. |
|[MMM-wiki](https://github.com/mihairinzis/MMM-wiki) |mrinzis |Displays random Wikipedia snippets. |

### Transport / Travel

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-ZAPTEC](https://github.com/PierreGode/MMM-ZAPTEC) |[Pierre Gode](https://github.com/PierreGode) |Display ZAPTEC charging API. |
|[DWD-RealtimeIrishRail](https://github.com/DavidLSmyth/DWD-RealtimeIrishRail) |DavidLSmyth |Display Realtime Irish Rail data for a targeted station. |
|[emt](https://github.com/jirsis/emt) |[jirsis](https://github.com/jirsis) |Estimated arrival time and distance Madrid buses. |
|[MMM-AC-aseag](https://github.com/j-hiller/MMM-AC-aseag) |[j-hiller](https://github.com/j-hiller) |Displays departures for ASEAG busses in Aachen, Germany. |
|[MMM-AtbSanntid](https://github.com/Springvar/MMM-AtbSanntid) |Springvar |Unofficial module showing departure times from given stops for the public transport service in Trøndelag, Norway - AtB. |
|[MMM-AT-Bus](https://github.com/Estanz0/MMM-AT-Bus) |[Estanz0](https://github.com/Estanz0) |Displays arrival time in minutes or scheduled arrival for a selected bus or stop in Auckland, NZ. |
|[MMM-Autobahn](https://github.com/JockeyDoe/MMM-Autobahn) |JockeyDoe|Traffic warnings for the German Autobahn. |
|[MMM-Avinor](https://github.com/kagjerde/MMM-Avinor) | KAG |Avinor flight schedule for airports in Norway. |
|[MMM-BartTimes](https://github.com/falafel2222/MMM-BartTimes) | Alex Goldstein |Bay Area Rapid Transit (BART) departure times. |
|[MMM-BCFerries](https://github.com/stonecrown/MMM-BCFerries) | stonecrown |Displays the current info for scheduled sailings of specified BC Ferries route. |
|[MMM-BdxBus](https://github.com/kuitin/MMM-BdxBus) | [kuitin](https://github.com/kuitin) |Hour bus station of Bordeaux. |
|[MMM-Bensinpriser](https://github.com/ItsMeBrille/MMM-Bensinpriser) |[ItsMeBrille](https://github.com/ItsMeBrille) |Display current fuel prices at your nearest gas station in Norway. |
|[MMM-Bixi](https://github.com/nictruong/MMM-Bixi) | [Nicolas Truong](https://github.com/nictruong) |Displays the number of available bikes and electric bikes on any Bixi stations in Montreal. |
|[MMM-Bluebikes](https://github.com/jschless/MMM-Bluebikes) | [jschless](https://github.com/jschless) |Displays the number of available bikes at selected stations of the Boston public bike system (Bluebikes). |
|[MMM-Bluelinky](https://github.com/Cyw00d/MMM-Bluelinky) |[Cyw00d](https://github.com/Cyw00d") |Displays some of your Hyundai's data on your Mirror, the code is based on [MMM-Tesla2](https://github.com/martinburheimtingstad/MMM-Tesla2). |
|[MMM-BMWConnected](https://github.com/jannekalliola/MMM-BMWConnected) | [jannekalliola](https://github.com/jannekalliola) |Displays information about your BMW from the BMW Connected Drive API. |
|[MMM-Bubi](https://github.com/balassy/MMM-Bubi) | [balassy](https://github.com/balassy) |Displays the number of available bikes on the selected stations of the Budapest public bike system (aka MOL Bubi). |
|[MMM-bustimes](https://github.com/73cirdan/MMM-bustimes) |cirdan |Display Dutch bus and some other public transports for a targeted set of bus stops. |
|[MMM-Bysykkel](https://github.com/JonasTriki/MMM-Bysykkel) | [JonasTriki](https://github.com/JonasTriki) |Display the availability of the city bikes around in Norway from A to B. |
|[MMM-Caltrain](https://github.com/efritz09/MMM-Caltrain) |efritz09 |Caltrain (San Francisco Bay Area) status monitoring. |
|[MMM-Caltrain](https://github.com/zzhenney/MMM-Caltrain) |[Zac Henney](https://github.com/zzhenney) |Display departure times or estimated time to departure for the selected Caltrain station. |
|[MMM-ClosestFlight](https://github.com/rc7/MMM-ClosestFlight) |RC7| Displays the closest aircraft's callsign and altitude using ADS-B data. |
|[MMM-CoupEscooters](https://github.com/bogomips/MMM-CoupEscooters) | Bogomips |Display COUP e-scooters around you and sort them by distance. It works for Berlin and other cities. |
|[MMM-CracowMPK](https://github.com/wkra/MMM-CracowMPK) |wkra |Real time tram departure from selected stop in Cracow (Poland). |
|[MMM-CTA](https://github.com/NateDee/MMM-CTA) |[NateDee](https://github.com/NateDee) |Displays arrival times for the Chicago Transit Authority 'L' system buses and trains. |
|[MMM-CuandoLlega](https://github.com/bibaldo/MMM-CuandoLlega) |bibaldo |Real time bus information from Rosario, Santa Fe, Argentina. |
|[MMM-DBF](https://github.com/Helpi90/MMM-DBF) |Helpi90 |Module to display train arrivals/departures (unofficial frontend for db navigator) with details for Germany. |
|[MMM-DCMetroTimes](https://github.com/kyle-kelly/MMM-DCMetroTimes) |[Kyle Kelly](https://github.com/kyle-kelly) |A fork of [MMM-DCMetroTrainTimes](https://github.com/AdamMoses-GitHub/MMM-DCMetroTrainTimes) (above) that also displays arrival times for buses. |
|[MMM-DCMetroTrainTimes](https://github.com/AdamMoses-GitHub/MMM-DCMetroTrainTimes) |AdamMoses-GitHub |Displays the arrival time of trains to any station in the Washington DC subway metro system (WMATA) as well as incidents reported for any of the line colors. |
|[MMM-DeLijn](https://github.com/wouter-heerwegh/MMM-DeLijn) | [wouter-heerwegh](https://github.com/wouter-heerwegh) |Retrieves live timings of busses for a specific bus stop. |
|[MMM-DisneyWaitTimes](https://github.com/gberg927/MMM-DisneyWaitTimes) | [gberg927](https://github.com/gberg927) |Displays ride wait times at the Disney World Parks. |
|[MMM-Dorba-Trails](https://github.com/drventure/MMM-Dorba-Trails) |[drventure](https://github.com/drventure) |Display status of mountain bike trails via the trailforks.com website. |
|[MMM-DublinRTPI](https://github.com/galaktor/MMM-DublinRTPI) |[galaktor](https://github.com/galaktor) |Customisable real-time stop data for Dublin Bus, Luas and IrishRail stops. |
|[MMM-DVB](https://github.com/skastenholz/MMM-DVB) |skastenholz |Station monitor for the Dresden/Germany local transport (DVB) bus, tram and train system. |
|[MMM-EFA-departures](https://github.com/sourceforge807/MMM-EFA-departures) |sourceforge807 |Station monitor for local transport companies using the EFA system. |
|[MMM-Elvira](https://github.com/balassy/MMM-Elvira) | [balassy](https://github.com/balassy) |Displays Hungarian public train departure times using real-time data from the "Elvira" service provided by the Hungarian national railway company (MÁV). |
|[MMM-EMTValencia](https://github.com/TheRaulXP/MMM-EMTValencia) |TheRaulXP |Get estimations for bus stops in the city of Valencia (Spain). |
|[MMM-Entur-tavle](https://github.com/Arve/MMM-Entur-tavle) |Arve |Display public transport information/departure boards for any public transport in Norway. |
|[MMM-FAA-Delay](https://github.com/nigel-daniels/MMM-FAA-Delay) |[nigel-daniels](https://github.com/nigel-daniels) |Display information published by the FAA on delays and weather conditions at some US airports. |
|[MMM-FlightRadarTracker](https://github.com/jesmak/MMM-FlightRadarTracker) |[jesmak](https://github.com/jesmak) |Module that tracks nearby planes based on Flightradar24 data. |
|[MMM-Flights](https://gitlab.com/khassel/MMM-Flights) |[karsten13](https://gitlab.com/karsten13) |Displays current flights in a defined area with a map containing the plane positions. |
|[MMM-FlightsAbove](https://github.com/E3V3A/MMM-FlightsAbove) |[E:V:A](https://github.com/E3V3A) |A flight radar that display airplane/flight details of what is currently flying in the airspace above some location. |
|[MMM-FlightTracker](https://github.com/tbouron/MMM-FlightTracker) |[tbouron](https://github.com/tbouron) |Module that uses ADS-B systems to track and display nearby planes. |
|[MMM-Fuel](https://github.com/fewieden/MMM-Fuel) |fewieden |Display Gas Station prices. |
|[MMM-Futar](https://github.com/balassy/MMM-Futar) | [balassy](https://github.com/balassy) |Displays Budapest public transport information directly from the Futár webservice. |
|[MMM-GeoTracking](https://github.com/asimhsidd/MMM-GeoTracking) |[asimhsidd](https://github.com/asimhsidd) |Geo-track a moving object on the map by continuously listening to a pubnub channel where the publisher (example file attached) has to publish the new location (lat, lon) as and when moves. |
|[MMM-GoogleMaps-Tracking](https://github.com/MartinGris/MMM-GoogleMaps-Tracking) |[MartinGris](https://github.com/MartinGris) |Tracking of multiple objects on a google map. Position can be updated by a notification. |
|[MMM-GoogleMapsTraffic](https://github.com/vicmora/MMM-GoogleMapsTraffic) |vicmora |Displays a Google map, centered at provided coordinates, with traffic information. |
|[MMM-google-route](https://github.com/mrdis/MMM-google-route) |mrdis |Displays the two best routes from an origin to a destination, using Google Directions API. |
|[MMM-GoogleTrafficTimes](https://github.com/pjestico/MMM-GoogleTrafficTimes) |pjestico |Lists travel times to requested locations taking into account Google traffic information. |
|[MMM-GoogleTrafficTimes](https://github.com/Jacopo1891/MMM-GoogleTrafficTimes) |[Jacopo1891](https://github.com/jacopo1891) |Lists travel times to requested locations taking into account Google traffic information with "classic view". |
|[MMM-GyeonggiBus](https://github.com/iceship/MMM-GyeonggiBus) |iceship|Gyeonggi-Do, South Korea Bus Location ETA Time, Remaining Seat information. |
|[MMM-HH-LocalTransport](https://github.com/georg90/MMM-HH-LocalTransport) |georg90 |Display local transport in Hamburg/Germany. |
|[MMM-HH-LocalTransport](https://github.com/skuethe/MMM-HH-LocalTransport) |skuethe |Display local transport in Hamburg/Germany. Now up to date. |
|[MMM-HK-Transport-ETA](https://github.com/winstonma/MMM-HK-Transport-ETA) |[winstonma](https://github.com/winstonma) |Display Estimated Time of Arrival (ETA) of Hong Kong public transport. |
|[MMM-transitfeed](https://github.com/bnitkin/MMM-transitfeed) |[bnitkin](https://github.com/bnitkin) |Upcoming departures for any transit agencies that publishes GTFS. |
|[mm-hsl-timetable](https://github.com/ZakarFin/mm-hsl-timetable) |ZakarFin |Display departures for public transport in Helsinki region - Finland. |
|[publika](https://github.com/alonsourbano/publika) |Alonso Urbano |Display local transport for different regions of Finland (Helsinki, Hämeenlinna, Joensuu, Jyväskylä, Kajaani, Kotka, Kouvola, Kuopio, Lahti, Lappeenranta, Mikkeli, Tampere, Oulu, Rovaniemi, Turku, Vaasa) |
|[MMM-idos](https://github.com/soyrubio/MMM-idos) |[soyrubio](https://github.com/soyrubio) |Display estimated departures for public transport stops in the Czech Republic. |
|[MMM-iHaveBeenThere](https://github.com/basti0001/MMM-iHaveBeenThere) |basti0001 |Visualizes your places where you have been traveled..or intend to go. |
|[MMM-Ilevia-Lille](https://github.com/Jilano5/MMM-Ilevia-Lille) |Jilano5 | time to the next buses, tramways from a list of stations / lines for Lille (Ilevia). |
|[MMM-imhdsk](https://github.com/Adman/MMM-imhdsk) |[Adman](https://github.com/Adman) |Display real-time estimations for public transport stops in Bratislava, Slovakia. |
|[MMM-JNV](https://github.com/michgue/MMM-JNV) |michgue |Station monitor for the Jena/Germany local transport (JNV) bus and tram. |
|[MMM-KVV](https://github.com/yo-less/MMM-KVV) |yo-less |Station monitor for the Karlsruhe/Germany local transport (KVV) bus, tram and train system. |
|[MMM-LAMetro](https://github.com/pbuabthong/MMM-LAMetro) |[pbuabthong](https://github.com/pbuabthong) |Shows real-time departures for LA Metro (Los Angeles, CA). |
|[MMM-LocalTransport](https://github.com/CFenner/MMM-LocalTransport) |CFenner |Display the next public transport connections for a certain route. |
|[MMM-LothianBuses](https://github.com/tbouron/MMM-LothianBuses) |[tbouron](https://github.com/tbouron) |Display live timetables for specific bus stops of Lothian buses network. |
|[MMM-Luxembourg-Public-Transport](https://github.com/MarinescuEvghenii/MMM-Luxembourg-Public-Transport) |MarinescuEvghenii |Luxembourg public transport departures in real time. |
|[MMM-lyft](https://github.com/kyle-kelly/MMM-lyft) |kyle-kelly |Estimated arrival times for lyft. |
|[MMM-MBTA](https://github.com/edward-shen/MMM-MBTA) |edward-shen |Displays information about a Massachusetts Bay Transportation Authority (MBTA) station, including upcoming arrivals and alerts and warnings. |
|[MMM-MercedesMe](https://github.com/ashishtank/MMM-MercedesMe) |[Ashish Tank](https://github.com/ashishtank) | Displays EV/Fuel status and Range of Mercedes cars. |
|[mmm-miami-transit](https://github.com/istvanfedak/mmm-miami-transit) |[istvanfedak](https://github.com/istvanfedak) |Displays the Miami Metrorail times for a given train station. |
|[MMM-MiBiciTuBici](https://github.com/bibaldo/MMM-MiBiciTuBici) |bibaldo |Displays the number of available bikes on the selected stations of Rosario, Santa Fe, Argentina public bike system (aka MOVI). |
|[MMM-MTA-NextBus](https://github.com/tie624/MMM-MTA-NextBus) |Tie |Displays the arrival time of the next few buses for a particular bus stop. This is for the Metropolitan Transit Authority (MTA) in New York City. |
|[MMM-mvgmunich](https://github.com/mrVragec/MMM-mvgmunich) |mrVragec |Displays the public transport information for Munich - Germany. |
|[MMM-MVVWiesty](https://github.com/wiesty/MMM-MVVWiesty) |wiesty |Module to display public transport 🚐 from Munich in Germany. |
|[MMM-MyCommute](https://github.com/qistoph/MMM-MyCommute) |Jeff Clarke |Displays your commute times to several destinations. Highly configurable. |
|[MMM-MyTraffic](https://github.com/htilburgs/MMM-MyTraffic) |HTilburgs |Real Time Dutch traffic information from the ANWB. Module is dead for now (there is a PR which seems to fix it). |
|[MMM-MyTTC](https://github.com/jclarke0000/MMM-MyTTC) |Jeff Clarke |Displays Toronto Transit schedule for your selected routes and stops. |
|[MMM-MyVolvo](https://github.com/mazim-co/MMM-MyVolvo) |[mazim](https://github.com/mazim-co) |Displays information about your Volvo from the Volvo Connect API. |
|[MMM-Nantes-TAN](https://github.com/normyx/MMM-Nantes-TAN) |normyx |time to the next buses, tramways or navibus from a list of stations / lines for Nantes (TAN). |
|[MMM-NCTtimes](https://gitlab.com/dnmmrdr1/MMM-NCTtimes) |dnmmrdr |Displays bus information for the Nottingham bus company, NCT. |
|[MMM-NesteBussAtB](https://github.com/ottopaulsen/MMM-NesteBussAtB) |ottopaulsen |Show how many minutes until the next bus(es) goes from given bus stops. |
|[MMM-nextbike](https://github.com/yo-less/MMM-nextbike) |yo-less |Station monitor for the nextbike bike-sharing network. |
|[MMM-NextTrains](https://github.com/CptMeetKat/MMM-NextTrains) |[CptMeetKat](https://github.com/CptMeetKat) |Display departures from Sydney train stations in NSW, Australia. |
|[MMM-NLDepartureTimes](https://github.com/Travelbacon/MMM-NLDepartureTimes) | [travelbacon](https://github.com/Travelbacon) |Shows departure times of Dutch public transport. Where you can sort on destination and group stops in one stop. Good for hubs where multiple lines and authorities merge, so yo have one stop instead of multiple. |
|[MMM-NMBS-Connection](https://github.com/Jan-Bart/MMM-NMBS-Connection) |Jan-Bart |Display upcoming trains between 2 NMBS/SNCB stations (Belgium). |
|[MMM-NsInfo](https://github.com/mfurious/MMM-NsInfo) |MFurious |Shows Dutch train departures from the NS (Dutch railways), based on a configurable train station. |
|[MMM-nstreinen](https://github.com/qistoph/MMM-nstreinen) |qistoph |Shows information on trains departuring a configurable Dutch trainstation. |
|[MMM-nyc-transit](https://github.com/elaniobro/MMM-nyc-transit) |[Elaniobro](https://github.com/elaniobro) | Real-time MTA subway countdown clock for stations you choose. Configurable for marquee and or list view. |
|[MMM-oebb-station-board](https://github.com/mscharl/MMM-oebb-station-board) | Michael Scharl |Shows trains and other public transports for a configured ÖBB-Station. |
|[MMM-OneBusAway](https://github.com/jugler/MMM-OneBusAway) |Jesus Silva |Shows ETA for buses for a given stop using OneBusAway API. |
|[MMM-OpelStatuses](https://github.com/santanachia/MMM-OpelStatuses) |Santanachia |Shows current production status of your Opel/Vauxhall. |
|[MMM-OsloCityBike](https://github.com/TobbenTM/MMM-OsloCityBike) |TobbenTM |Shows nearby CityBike stations in Oslo, and the number of bikes available at each. |
|[MMM-Paris-RATP-PG](https://github.com/da4throux/MMM-Paris-RATP-PG) |da4throux |Time to the next buses, metros, rers & tramways for Paris Network (RATP), along with: the traffic status for selected lines, the risk of rain in the next hour, autolib and velib stations status. |
|[MMM-PasadenaTransit](https://github.com/pbuabthong/MMM-PasadenaTransit) |[pbuabthong](https://github.com/pbuabthong) |Shows real-time departures for Pasadena Transit. |
|[MMM-pathtime](https://github.com/Comf0rTS1997/MMM-pathtime) |comf0rts |An unofficial module to show Port Autority Trans-Hudson(PATH) Train schedules. |
|[MMM-pekavm](https://github.com/ytmytm/MMM-pekavm) |ytmytm |Station monitor for tram and bus system in Poznań. |
|[MMM-PGHBus](https://github.com/yuhanx0728/MMM-PGHBus) |yuhanx0728 |Real Time Pittsburgh bus information from Port Authority. |
|[MMM-PublicTransportBerlin](https://github.com/deg0nz/MMM-PublicTransportBerlin) |deg0nz |Display departures for public transport in Berlin and Brandenburg (Covers VBB Area). |
|[MMM-PublicTransportHafas](https://github.com/KristjanESPERANTO/MMM-PublicTransportHafas) |KristjanESPERANTO |Displays departure information for public transport in Germany. The [hafas-client](https://github.com/public-transport/hafas-client) is used to query the information. The interface of the Deutsche Bahn is used as standard, this includes most of the local networks with buses, trams, etc. However, other hafas interfaces can also be used. |
|[MMM-PublicTransportVVO](https://github.com/ChristianGeie/MMM-PublicTransportVVO) |ChristianGeie |Display live departures from public passenger transport service of the 'Verkehrsverbund Oberelbe' (VVO). |
|[MMM-RATP](https://gitlab.com/closingin/mmm-ratp) |[closingin](https://gitlab.com/closingin) |Display next passing times and traffic information from the RATP for Metros, RERs, and Tramways of Paris, France. Fully featured. |
|[MMM-ResRobot](https://github.com/Alvinger/MMM-ResRobot) |Alvinger |Public transport information for Sweden. |
|[MMM-RMV](https://github.com/Com-Lum/MMM-RMV) |Com-Lum |Rhein-Main local transport system (RMV) - Departure Monitor. |
|[MMM-RNV](https://github.com/jalibu/MMM-RNV) |[jalibu](https://github.com/jalibu) |A departure monitor for stations within the Rhein-Neckar-Verkehr (RNV) public traffic network using the new API. |
|[MMM-RNV](https://github.com/jupadin/MMM-RNV) |[jupadin](https://github.com/jupadin) |Departure Monitor for stations in the Rhein-Neckar-Verkehr (RNV) public traffic network using the new API. |
|[MMM-RNV](https://github.com/bogenpirat/MMM-RNV) |bogenpirat |Monitor a given station in the RNV traffic network. |
|[MMM-RVV](https://github.com/sebikolon/MMM-RVV) |[sebikolon](https://github.com/sebikolon/MMM-RVV "github.com/sebikolon") |Departure monitor for the RVV (Regensburger Verkehrsverbund) public transport (bus) system (Bavaria/Germany). |
|[MMM-SeawayLockTraffic](https://github.com/ProfKP/MMM-SeawayLockTraffic) |ProfKP|Display order of turn information for ships transiting the St Lawrence Seaway Locks. |
|[MMM-SG-Transport-V2](https://github.com/mosesyong/MMM-SG-Transport-V2) |[mosesyong](https://github.com/mosesyong) |Display bus transport info in Singapore. |
|[MMM-Skyss](https://github.com/PabloDons/MMM-Skyss) |PabloDons |Based on MMM-Ruter, but for the municipality of Hordaland in Norway. |
|[MMM-SL-PublicTransport](https://github.com/boghammar/MMM-SL-PublicTransport) |boghammar |Display public transport in Stockholm/**Sweden**. |
|[MMM-SNCF](https://github.com/jvanoost/MMM-SNCF) |jvanoost |Display upcoming trains between 2 SNCF stations (France). |
|[MMM-socialbicycles](https://github.com/0lek/MMM-socialbicycles) |0lek |Station monitor for bicycle networks based on the Socialbicycles API/Infrastructure, e.g. Wavelo in Kraków, Poland. |
|[MMM-Star-Metro](https://github.com/alexandreLavenant/MMM-Star-Metro) |alexandreLavenant |Display upcoming metros in Rennes (France). |
|[MMM-stib](https://github.com/danito/MMM-stib) |danito |Display the next transports for any given STIB (Brussel/Belgium) station. |
|[MMM-stib2](https://github.com/bendardenne/MMM-stib2) |bendardenne |STIB waiting times. Re-write of danito's MMM-stib, using the official STIB API and no XML parsing. |
|[MMM-SwissCommute](https://github.com/nixnuex/MMM-SwissCommute) |nixnuex |Display the next departures for your favorite (train) connection in Switzerland (SBB). |
|[MMM-SwissStationboard](https://github.com/vanhoekd/MMM-SwissStationboard) |vanhoekd |Display the next departures in every direction for your favorite trainstation in Switzerland with delay information. |
|[MMM-swisstransport](https://github.com/Bangee44/MMM-swisstransport) |Bangee44 |Display train departures from your favourite train station. |
|[MMM-TakeAndDrive](https://github.com/sejka/MMM-TakeAndDrive) |sejka |Shows nearest scooters/cars/mopeds/bikes to rent in your area. Comes with direction and distance info. |
|[MMM-Tankerkoenig](https://github.com/wiesty/MMM-Tankerkoenig) |[wiesty](https://github.com/wiesty)|Module to display the local gas prices in Germany (Tankstellen-Preise). |
|[MMM-Tesla](https://github.com/mattdy/MMM-Tesla) |mattdy |Display Tesla data from either [TeslaFi](https://teslafi.com) or [Tessie](https://www.tessie.com). |
|[MMM-Tesla3](https://github.com/usncahill/MMM-Tesla3) |usncahill |Display Tesla data directly from Tesla API. Customizable GUI based on [MMM-TeslaMate](https://github.com/denverquane/MMM-Teslamate). |
|[MMM-TeslaLogger](https://github.com/spitzlbergerj/MMM-TeslaLogger) |[spitzlbergerj](https://github.com/spitzlbergerj) |Displays data from [TeslaLogger](https://github.com/bassmaster187/TeslaLogger) or/and [TeslaMate](https://github.com/adriankumpf/teslamate) via MQTT. |
|[MMM-TeslaMate](https://github.com/denverquane/MMM-Teslamate) |denverquane |Display live Tesla status using the Teslamate self-hosted monitoring system and MQTT Broker. |
|[MMM-TeslaStatus](https://github.com/aduyng/MMM-TeslaStatus) |aduyng |Display my tesla status using data from firebase realtime database. |
|[MMM-TFL-Status](https://github.com/emanuele-albini/MMM-TFL-Status) |[emanuele-albini](https://www.emanuelealbini.com) |Status board for TFL (Transport For London) lines including London Tube, Elizabeth line, Tram, DLR, Bus, River Coach. |
|[MMM-TMB](https://github.com/jaumebosch/MMM-TMB) |[jaumebosch](https://github.com/jaumebosch) |Display Barcelona's TMB bus times by line and stop. |
|[mm-tkl-timetable](https://github.com/JurnetFIN/mm-tkl-timetable) |JurnetFIN |Display departures for public transport in Tampere region - Finland. |
|[MMM-TomTomCalculateRouteTraffic](https://github.com/teemoo7/MMM-TomTomCalculateRouteTraffic) |[teemoo7](https://github.com/teemoo7) |Calculate routes with TomTom API (free), and display travel time with traffic delays. |
|[MMM-TomTomTraffic](https://github.com/bendardenne/MMM-TomTomTraffic) |bendardenne |Show a map of a given area with TomTom traffic information. |
|[MMM-TomTomTrafficIncidents](https://github.com/Travelbacon/MMM-TomTomTrafficIncidents) |[travelbacon](https://github.com/Travelbacon) |Shows on a TomTom map of your location the current traffic and actual traffic incidents like crashes and road construction. You can choose if you want traffic delay/jam or traffic speed/flow to be displayed. |
|[MMM-Toulouse-Transports](https://github.com/LoneWanderer-GH/MMM-Toulouse-Transports) |[LoneWanderer-GH](https://github.com/LoneWanderer-GH) |time to the next buses lines for Toulouse (Tisseo). |
|[MMM-TracCar](https://github.com/asimhsidd/MMM-TracCar) |[asimhsidd](https://github.com/asimhsidd) |Track moving objects through Traccar.org APIs on google maps. This is based on a websocket connection to the Traccar.org server over which the locations of all the registered users are received upon any update. Not only the markers are updated but also the map's center & zoom level. All online users have a green icon, rest are red. Error handling is built in too. |
|[MMM-Traffic](https://github.com/SamLewis0602/MMM-Traffic) |[SamLewis0602](https://github.com/samlewis0602) |Display commute travel time with current traffic conditions factored in. Can be used for driving, biking, walking, and public transit. |
|[MMM-TrainConnections](https://github.com/Bangee44/MMM-TrainConnections) |Bangee44 |Display trains from your favorite departure station to any destination in Europe. |
|[MMM-Trains-Trafikverket](https://github.com/per-garden/MMM-Trains-Trafikverket) |per-garden |Module to display train departure times for railway stations within Sweden, as supplied by the Swedish Transport Administration (Trafikverket). |
|[MMM-TranslinkBrisbane](https://github.com/dekinet/MMM-TranslinkBrisbane) |dekinet |Simple display of train departure times for Brisbane (Australia). |
|[MMM-MyTransitTime](https://github.com/SageBrushes/MMM-MyTransitTime) |SageBrushes |Display step by step directions to a location and provide an estimated time of arrival using Google Maps API. |
|[MMM-TransLoc](https://github.com/OrangeHoopla/MMM-TransLoc) |OrangleHoopla |Display TransLoc locations for a bus stop, used by the Rider App. |
|[MMM-TransporteCABA](https://github.com/luccapolastri/MMM-TransporteCABA) |[luccapolastri](https://github.com/luccapolastri) / [Satoshiwoniisama](https://github.com/Satoshiwoniisama) |Module that displays real time information of the public transportation service in CABA, Buenos Aires, Argentina. |
|[MMM-Tronity](https://github.com/robotfishe/MMM-Tronity) |[robotfishe](https://github.com/robotfishe) |Pull charging and range data from your EV via Tronity Platform. |
|[MMM-Tube-Status](https://github.com/nigel-daniels/MMM-Tube-Status) |[nigel-daniels](https://github.com/nigel-daniels) |Simple at-a-glance display of the London Underground system status. See [MMM-TFL-Status](https://github.com/emanuele-albini/MMM-TFL-Status) for more modes (e.g., Elizabeth line, DLR, Buses, Tram, etc.). |
|[MMM-TUZSAZaragoza](https://github.com/rafagale/MMM-TUZSAZaragoza) |[rafagale](https://github.com/rafagale) | Get estimations for bus stops in the city of Zaragoza (Spain). |
|[MMM-uber](https://github.com/kyle-kelly/MMM-uber) |kyle-kelly |Estimated arrival times for UBER. |
|[MMM-UKLiveBusStopInfo](https://github.com/AndyHazz/MMM-UKLiveBusStopInfo) |AndyHazz |This module displays LIVE UK information about a specific bus stop and the routes that serve it. |
|[MMM-UKLiveTrainDepartures](https://github.com/XBCreepinJesus/MMM-UKLiveTrainDepartures) |[CreepinJesus](https://github.com/XBCreepinJesus) |Show live train departure/arrival times for the UK's National Rail network. |
|[MMM-UKNationalRail](https://github.com/mattdy/MMM-UKNationalRail) |mattdy |This module displays LIVE UK National Rail train arrivals & departures from a specified station. |
|[MMM-Vasttrafik-PublicTransport](https://github.com/Xkhi/MMM-Vasttrafik-PublicTransport) |Xkhi |Display public transport operated by Västtrafik for western part of Sweden, including Gothenburg. This version is updated to support multi-filtering and Vasttrafik's API version 4. |
|[MMM-Vasttrafik-PublicTransport](https://github.com/bureus/MMM-Vasttrafik-PublicTransport) |bureus |Display public transport operated by Västtrafik for western part of Sweden, including Gothenburg. Uses Vasttrafik's API version 2. |
|[MMM-VolvoOnCall](https://github.com/eouia/MMM-VolvoOnCall) |eouia |Display Volvo car status and trip information by VolvoOnCall. |
|[MMM-Vrr](https://github.com/Klizzy/MMM-Vrr) |[Klizzy](https://github.com/Klizzy) |Easy configuration module to display bus and train arrivals/departures with different display types for Germany (VRR and more EFA). |
|[MMM-VTA-Live](https://github.com/nigel-daniels/MMM-VTA-Live) |[nigel-daniels](https://github.com/nigel-daniels) |Updated: You can now monitor live arrival times at many CA, Bay Area transit stops. This covers BART, VTA, etc. |
|[MMM-vvsDeparture](https://github.com/fhinder/MMM-vvsDeparture) |[Fabian Hinder](https://github.com/fhinder) |Display departures for public transport in Stuttgart (Covers VVS Area). Based on MMM-vvsDebarture by Niklas Kappler, changed deprected request dependency. |
|[MMM-WeasleyClock](https://github.com/BrianHepler/MMM-WeasleyClock) |[Brian Hepler](https://github.com/BrianHepler) |Displays a clock that shows your family's location via OwnTracks. |
|[MMM-weconnectid](https://github.com/NikolasRupp/MMM-weconnectid) |[NikolasRupp](https://github.com/NikolasRupp) |Shows Status of your VW ID Car based on We Connect. |
|[MMM-WienerLinien](https://github.com/fewieden/MMM-WienerLinien) |fewieden |Display Public Transport timetable of Vienna/Austria. |
|[MMM-yandex-route](https://github.com/DimmanT/MMM-yandex-route) |DimmanT |Displays car routes on the map, using Yandex.Maps API. |
|[MMM-TrainTimesRTT](https://github.com/tticehurst/MMM-TrainTimesRTT) |[tticehurst](https://github.com/tticehurst) |Displays live train times making use of the [RTT.io](https://api.rtt.io) api. |
|[MMM-IdF-Transport](https://github.com/FalseIlyu/MMM-IdF-Transport) |[FalseIlyu](https://github.com/FalseIlyu) |Display next bus/tramway/metro/train in the Paris/Ile-de-France région in France using IDFM API. |
|[MMM-IDF-LOCALTRANSPORT](https://github.com/djey47/MMM-IDF-LOCALTRANSPORT) |[djey47](https://github.com/djey47) |Local transport in IDF (STIF) module based on [MMM-Paris-RATP-PG](https://github.com/da4throux/MMM-Paris-RATP-PG). |

### Voice Control

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-alexa](https://github.com/sakirtemel/MMM-alexa) |sakirtemel |Amazon Alexa integration with using JavaScript only. |
|[MMM-AlexaControl](https://github.com/JoChef2/MMM-AlexaControl) |JoChef2 |The MMM-AlexaControl module allows you to control your Mirror with Alexa (every device that support Wemos devices). You can turn it on and off, change the page and send notifications to other modules. |
|[MMM-AlexaOnOff](https://github.com/shbatm/MMM-AlexaOnOff) |shbatm| Simple Mirror Control from External Home Assistant (Alexa/Google Home/HASS.io). |
|[MMM-awesome-alexa](https://github.com/dolanmiu/MMM-awesome-alexa) |dolanmiu |Easy, hands free Amazon Alexa integration; activated, simply by saying "Alexa". |
|[MMM-GoogleAssistant](https://github.com/gauravsacc/MMM-GoogleAssistant) |gauravsacc |Google Assistant integration using python library. Activated using hotword 'Ok Google'. |
|[MMM-GoogleAssistant](https://github.com/bugsounet/MMM-GoogleAssistant) |[bugsounet](https://wiki.bugsounet.fr) |MMM-GoogleAssistant is an real embedded Google assistant on MagicMirror². [Maintained]. |
|[MMM-GoogleTTS](https://github.com/MMRIZE/MMM-GoogleTTS) |MMRIZE |Text-to-Speech module with Google Cloud TTS API. Give a voice to your Mirror. |
|[Hello-Lucy](https://github.com/mykle1/Hello-Lucy) |Mykle1 |Hide/Show individual modules and pages of modules with custom audio responses that you create. |
|[MMM-Hello-Mirror](https://github.com/Matzefication/MMM-Hello-Mirror) |Matzefication |Voice-Control module based on Google Speech Recognizer (annyang). Send a notification to all other modules on voice detection. |
|[MMM-Hive](https://github.com/NateBrownProjects/MMM-Hive) |NateBrownProjects |Implements H.I.V.E AI into your mirror. |
|[MMM-kalliope](https://github.com/kalliope-project/MMM-kalliope) |sispheor |Control MM from Kalliope assistant. |
|[magic-mirror-voice](https://github.com/whyjustin/magic-mirror-voice) |whyjustin |Voice control based on based on Sphinx and Alexa. |
|[MMM-MirrorMirrorOnTheWall](https://github.com/joanaz/MMM-MirrorMirrorOnTheWall) |joanaz |Alexa voice control to show/hide modules, search for images or Youtube video, and display them with the search term on the mirror. |
|[MMM-OTIS](https://github.com/Gomez0015/MMM-OTIS) |Gomez0015 |Machine learning AI to take input and pass it through the AI to get an answer, best use is when combined with other modules to have full control over MagicMirror² with voice. |
|[MMM-Polly](https://github.com/dgburr/MMM-Polly) |dgburr |Text-to-Speech using Amazon Polly. |
|[MMM-Porcupine](https://github.com/SikandAlex/MMM-Porcupine) |SikandAlex |Picovoice Porcupine hotword detection, works with MMM-AssistantMk2. |
|[MMM-TTS](https://github.com/fewieden/MMM-TTS) |fewieden |Offline Text-To-Speech based on festival. |
|[MMM-voice](https://github.com/fewieden/MMM-voice) |fewieden |Offline Voice Recognition Module, with ability to control other modules, based on pocketsphinx. |
|[MMM-Voice-Commands](https://github.com/Veldrovive/MMM-Voice-Commands) |Veldrovive |Highly configurable voice control based on annyang. |
|[MMM-Voice-Control](https://github.com/dr4ke616/MMM-Voice-Control) |dr4ke616 |Voice control based on annyang. |
|[voicecontrol](https://github.com/alexyak/voicecontrol) |alexyak |Voice control based on snowboy. |
|[MMM-WhisperGPT](https://github.com/Nikro/MMM-WhisperGPT) |[Nikro](https://nikro.me) |Adds a personal ChatGPT (3.5) voice-controlled (through PicoVoice, Whisper, Mimic3) assistant. |
|[MMM-WebSpeechTTS](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS) |KristjanESPERANTO |A Text-To-Speech module which uses the Web Speech API of the browser. It is in an early stage of development. So far only German is supported. |

### Weather

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-2Day-NOAA-Forecast](https://github.com/jinserk/MMM-2Day-NOAA-Forecast) |[Jinserk Baik](https://github.com/jinserk) |Show 4 consecutive 12-hr forecast, provided by [NOAA National Weather Service API](https://www.weather.gov/documentation/services-web-api). No user registration nor API-key required. |
|[MMM-3Day-Forecast](https://github.com/nigel-daniels/MMM-3Day-Forecast) |[nigel-daniels](https://github.com/nigel-daniels) |Simple display of today, tomorrow & next-day, designed to work with MMM-Weather-Now. Now uses Open Weather as WeatherBit reduced the free service to an unusable level :( If you installed an older version ( < 18 Oct 2022 ), please update and get a new api key! |
|[MMM-AareGuru](https://github.com/buge/MMM-AareGuru) |[buge](https://github.com/buge) |Displays the temperature from [aare.guru](https://aare.guru) for the river Aare in Switzerland (in Brienz, Interlaken, Thun, Bern, Hagneck, Biel or Brugg). |
|[MMM-AirNow](https://github.com/nigel-daniels/MMM-AirNow) |[nigel-daniels](https://github.com/nigel-daniels) |Simple display of air quality based on the US AirNow API. |
|[MMM-AirQuality](https://github.com/CFenner/MMM-AirQuality) |CFenner |Display the air quality index for a certain location. |
|[MMM-AirQualityv2](https://github.com/cslev/MMM-AirQuality) |cslev |Fork from CFenner's repo and extended with a new layout setting to print location data as a header. |
|[MMM-Airly](https://github.com/mstarzec386/MMM-Airly) |mstarzec386 |Air pollution in Polish cities. Data from [airly](https://airly.eu/). |
|[MMM-AQI](https://github.com/ryck/MMM-AQI) |ryck |Module to get the Air Quality Index (AQI) using the World Air Quality Index project API. |
|[MMM-aqicn](https://github.com/gpailler/MMM-aqicn) |[gpailler](https://github.com/gpailler) |Display the air quality index from [aqicn](https://aqicn.org) project. |
|[MMM-aviationwx](https://github.com/stuloh/MMM-aviationwx) |stuloh |Display aviation weather (METAR) and FAA delay data for continental U.S. airports. |
|[MMM-bergfex](https://github.com/nebulx29/MMM-bergfex) |nebulx |Displays snow reports from bergfex.at. |
|[MMM-bergfex](https://gitlab.com/FatTony404/MMM-bergfex) |FatTony404 |Displays snow reports from bergfex.at, forked version. Countries provided by bergfex.at can be configured and set. |
|[MMM-BMW-OW](https://github.com/mykle1/MMM-BMW-OW) |Mykle1 |Weather designed for bottom bar position, now using the OpenWeather API. |
|[MMM-CanadianPublicWeatherAlerts](https://github.com/aSouchereau/MMM-CanadianPublicWeatherAlerts) |aSouchereau |Gets weather watches, warnings, and advisories for user specified regions. Using alert data published by Environment Canada. |
|[MMM-Climacell-Hourly](https://github.com/mykle1/MMM-Climacell-Hourly) |Mykle1 |Hourly weather designed for bottom bar position using the Climacell API. |
|[MMM-Currentweather-MQTT](https://github.com/spitzlbergerj/MMM-Currentweather-MQTT) |[spitzlbergerj](https://github.com/spitzlbergerj) |Extension of the standard module currentweather by the possibility to process and integrate MQTT telegrams of an own weather station. |
|[MMM-Buienradar](https://github.com/StefanNienhuis/MMM-Buienradar) |[StefanNienhuis](https://github.com/StefanNienhuis) |This module will show a map with the weather forecast provided by Buienradar. |
|[MMM-DefaultWeatherAnimated](https://github.com/MatthiPi/MMM-DefaultWeatherAnimated) |MatthiPi |Adds animated icons and changes layout of default weather plugin. |
|[MMM-DHT](https://github.com/ckoutavas/MMM-DHT) |ckoutavas |Reads the temperature and humidity from a DHT22 sensor and displays one or both with custom coloring based on a temperature/humidity range you specify. |
|[MMM-DHT-Sensor](https://github.com/grenagit/MMM-DHT-Sensor) |Grena |Display the current temperature and humidity from DHT11, DHT22 and AM2302 sensors. |
|[MMM-DWD-WarnWeather](https://github.com/LukeSkywalker92/MMM-DWD-WarnWeather) |LukeSkywalker92 |Displays weather warnings for Germany. |
|[MMM-DWD-Pollen](https://github.com/carstendirks/MMM-DWD-Pollen) |carstendirks |Displays Pollen data from DWD for Germany. |
|[MMM-dht22](https://github.com/nebulx29/MMM-dht22) |nebulx29 |Displays temperature/humidity readings from DHT22 sensor connected via GPIOs. |
|[MMM-DynamicWeather](https://github.com/scottcl88/MMM-DynamicWeather) |scottcl88|A heavily configurable module to display different animations based on current weather and show customized event effects. |
|[MMM-EnvCanada](https://github.com/CharlesMorris78/MMM-EnvCanada) |CharlesMorris78 |Module to display weather forecast information from Environment Canada. |
|[MMM-Farevarsel](https://github.com/mabahj/MMM-Farevarsel) |mabahj |Shows the text based weather alerts from the Norwegian Meteorological Institute (the Yr weather providers). Norwegian language only. |
|[MMM-FF-multigeiger](https://github.com/shin10/MMM-FF-multigeiger) |shin10 |Show radiation charts from [https://multigeiger.citysensor.de](https://multigeiger.citysensor.de). |
|[MMM-FHEM](https://github.com/BenRoe/MMM-FHEM) |BenRoe |Display Readings/Values from your FHEM device like temperature or humidity. |
|[MMM-FloGraph](https://github.com/kagjerde/MMM-FloGraph) |KAG | Displays tide graph for Norway. |
|[MMM-Flo](https://github.com/kagjerde/MMM-Flo) |KAG | Displays tide table for Norway. |
|[MMM-forecast-io](https://github.com/dmcinnes/MMM-forecast-io) |dmcinnes |Display weather based on forecast API. |
|[MMM-forecast-io](https://github.com/idoodler/MMM-forecast-io) |idoodler |Fork of [MMM-forecast-io](https://github.com/dmcinnes/MMM-forecast-io) Display weather based on forecast API. Uses the `INDOOR_TEMPERATURE` notification to display the indoor temperature emitted by some modules. |
|[MMM-GameOfLife](https://github.com/raywo/MMM-GameOfLife) |raywo |Displays a grid simulating the [Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life). |
|[MMM-HDC1080](https://github.com/MichaelF1/MMM-HDC1080) |MichaelF1|Display the temperature and humidity of the I2C-based HDC1080-sensor. |
|[MMM-IndoorTemp](https://github.com/sebastianhodapp/MMM-IndoorTemp) |sebastianhodapp |The module emits the notification "INDOOR_TEMPERATURE" to display the indoor temperature received via a subscribed MQTT topic in the default [Current Weather module](https://github.com/MichMich/MagicMirror/tree/develop/modules/default/currentweather). |
|[MMM-IndoorTemperature-Endpoint](https://github.com/buxxi/MMM-IndoorTemperature-Endpoint) |buxxi |This module exposes a HTTP-endpoint on the MagicMirror² that can receive the indoor temperature and then emits that value as notification "INDOOR_TEMPERATURE". |
|[MMM-IQAir](https://github.com/PavlenkoM/MMM-IQAir) |[PavlenkoM](https://github.com/PavlenkoM) |Air quality widget based on [IQAir API](https://www.iqair.com). |
|[MMM-LocalTemperature](https://github.com/glitch452/MMM-LocalTemperature) |glitch452 |Show the temperature and/or humidity from a DHT11, DHT22, or AM2302 sensor. |
|[MMM-loldht22](https://github.com/cslev/MMM-loldht22) |cslev |Show the temperature and humidity from a DHT22 sensor. This module uses the loldht_22 library and can work inside a docker container, i.e., when your Magicmirror² is inside a docker. Lot of settings can be made for how the temperature/humidity data are shown. Change colors, icons, layout, as well as, define threshold values when icons/colors should change according to the temperature. |
|[MMM-Looko2-aq](https://github.com/marska/MMM-Looko2-aq) |marska |Display the air quality index from [looko2](https://looko2.pl) sensor. |
|[MMM-Luftdaten](https://github.com/pixxelfriend/MMM-Luftdaten) |[pixxelfriend](https://github.com/pixxelfriend) |Displays data (particulate matter PM2.5/PM10, temperature, pressure) from air quality sensors, connected to [sensor.community](https://sensor.community) or local wifi. |
|[MMM-MarineWeather](https://github.com/grenagit/MMM-MarineWeather) |Grena |Display the current marine weather (water and air temperatures, wind and wave conditions). |
|[MMM-MarsWeather](https://github.com/rcollie/MMM-MarsWeather) |rcollie | Display current weather on Mars as provided by The {MAAS} API. |
|[MMM-meteoblueCurrent](https://github.com/Bangee44/MMM-meteoblueCurrent) |Bangee44 |Display current weather based on the Meteoblue.com API. |
|[MMM-Moon](https://github.com/EnderFlop/MMM-Moon) |EnderFlop |Displays moonrise, moonset, and an image of the moon using AstronomyAPI. |
|[mmm-moon-phases](https://github.com/spectroman/mmm-moon-phases) |Spectroman |Show an image of the current moon phase. |
|[MMM-MoonPhase](https://github.com/NolanKingdon/MMM-MoonPhase) | Nolan Kingdon |Presents the real-time moon phase. |
|[MMM-MyDutchWeather](https://github.com/htilburgs/MMM-MyDutchWeather) |HTilburgs |Displays local Dutch weather from the KNMI 10-minutes netwerk. |
|[MMM-MyWeather](https://github.com/martinkooij/MMM-MyWeather) |Martin Kooij |Weather module based on the Weatherbit API. |
|[MMM-NL-rain-intensity](https://github.com/thekampany/MMM-NL-rain-intensity) |theKampany |Do I need an umbrella when i go out, or shall i take my chances? Shows rainintensity for a location in the Netherlands in the next hour. |
|[MMM-NOAA3](https://github.com/cowboysdude/MMM-NOAA3) |[cowboysdude](https://github.com/cowboysdude) |Different providers for users to choose from. Shows current plus 3 day forecast. Mouseover shows forecast, with Air, UV, Humidity, Sunrise and Set. |
|[MMM-NOAATides](https://github.com/crice009/MMM-NOAATides) |[crice009](https://github.com/crice009) |Graph daily low and high tide predictions for a given NOAA tide station, and measured data as it is reported. Data is pulled from [NOAA-tidesandcurrents](https://tidesandcurrents.noaa.gov/map/index.html). Data is a free service - no API key. |
|[MMM-Netatmo](https://github.com/CFenner/MMM-Netatmo) |CFenner |Display your Netatmo in/outdoor weather station data. |
|[MMM-OneCallWeather](https://github.com/KristjanESPERANTO/MMM-OneCallWeather) |KristjanESPERANTO |Display current and forecast weather based on the Openweathermap OneCall API data with alternative formatting. |
|[MMM-OpenmapWeather](https://github.com/sathyarajv/MMM-OpenmapWeather) |SathyarajV |Display current weather as image based on the Openmap Weather API data with different formatting. |
|[MMM-OpenWeatherMapForecast](https://github.com/MarcLandis/MMM-OpenWeatherMapForecast) |MarcLandis |A weather module that displays current, hourly and daily forecast information using data from the OpenWeatherMap One Call API. This is based on the MMM-DarkSkyForecast module by jclarke0000. |
|[MMM-PilotWX](https://github.com/mykle1/MMM-PilotWX) |Mykle1 |Static or Rotating Weather for Pilots. International ICAO's. |
|[MMM-PirateSkyForecast](https://github.com/dankerthrone/MMM-PirateSkyForecast) |dankerthrone |Almost completely unchanged fork of the beautiful MMM-DarkSkyForecast but uses the **pirateweather.net API since DarkSky is EOL**. |
|[MMM-Pollen](https://github.com/vincep5/MMM-Pollen) |vincep5 |Display pollen.com information for your US zipcode. |
|[MMM-pollen](https://github.com/devduisburg/MMM-pollen) |devduisburg |Display 2 day pollen forecast based on DWD geoserver data. |
|[MMM-Pollen-FR](https://github.com/lekesako/MMM-Pollen-FR) |[lekesako](https://github.com/lekesako) |Display pollen.fr information for your FR region code. |
|[MMM-PurpleAir](https://github.com/ajones/MMM-PurpleAir) |[ajones](https://github.com/ajones) |Display air quality sensor data from [Purple Air](https://www2.purpleair.com). |
|[MMM-RBB-Weather](https://github.com/nkl-kst/MMM-RBB-Weather) |[nkl-kst](https://github.com/nkl-kst) |Display RBB weather data. |
|[MMM-rainfc](https://github.com/73cirdan/MMM-rainfc) |cirdan |2 hour Dutch rain forecast graph based on Buienradar. |
|[MMM-RainForecast](https://github.com/jupadin/MMM-RainForecast) |[jupadin](https://github.com/jupadin) |Show rain forecast weather maps based on OpenStreeMap. Highlight multiple points of interest with colored markers. |
|[MMM-rain-forecast](https://github.com/spoturdeal/MMM-rain-forecast) |Carl |Graphical rain forecast for the Netherlands, no dependies or outside scripts needed. Superfast with scalable vector graphics in desired color. |
|[MMM-RAIN-MAP](https://github.com/jalibu/MMM-RAIN-MAP) |[Jalibu](https://github.com/jalibu) |A rain radar map based on OpenStreetMap. Multiple location markers, option for alternating positions and zoom levels. |
|[MMM-RainForecast-FR](https://github.com/tttooommm56/MMM-RainForecast-FR) |[tttooommm56](https://github.com/tttooommm56) |Graphical and textual rain forecast for France. |
|[MMM-RAIN-RADAR](https://github.com/jojoduquartier/MMM-RAIN-RADAR) |jojoDuQuartier |Displays a Precipitation Radar for your location. |
|[MMM-VigilanceMeteoFrance](https://github.com/grenagit/MMM-VigilanceMeteoFrance) |Grena |Display the current level of vigilance of weather phenomena and associated risks for France. |
|[MMM-VigiCrues](https://github.com/grenagit/MMM-VigiCrues) |Grena |Display the last value of water level at a station in the Vigicrues network in France. |
|[MMM-RecentRainfall](https://github.com/vincep5/MMM-RecentRainfall) |vincep5 |Display recent US rainfall with a small map of your state. |
|[MMM-Regenradar](https://github.com/Linas1234/MMM-Regenradar) |Linas1234 |Rain radar for locations in Germany. The weather dates were provided by [Morgenwirdes](https://morgenwirdes.de). |
|[MMM-RemoteTemperature](https://github.com/balassy/MMM-RemoteTemperature) | [balassy](https://github.com/balassy) |Displays the temperature from a remote sensor that is capable to POST the measured value through HTTP protocol in JSON. |
|[MMM-NestRemoteThermostat](https://github.com/sisimomo/MMM-NestRemoteThermostat) | [sisimomo](https://github.com/sisimomo) |Display a Nest Like thermostat from a remote sensor that is capable to POST values through HTTP protocol. It is designed to be generic. Useful when having Home Assistant and MagicMirror². |
|[MMM-SmokedMirror](https://github.com/Santanachia/MMM-SmokedMirror) |Santanachia |Air pollution in Polish cities. |
|[MMM-SwissLakeTemperature](https://github.com/roufri/MMM-SwissLakeTemperature) |[roufri](https://github.com/roufri) |Display the water temperature of a Swiss lake at a given point. |
|[MMM-TAF](https://github.com/imperian/MMM-TAF) |imperian |Display METAR and TAF data for airports world-wide. |
|[MMM-Temperature](https://github.com/Tom-Hirschberger/MMM-Temperature) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Display tempature, humdity, and more of DHT11, DHT22, BMT280, HTU21, DS18B20 or other sensors. |
|[MMM-UKMOWeatherWarnings](https://github.com/maloakes/MMM-UKMOWeatherWarnings) |maloakes |Display weather warnings for the UK issued by UK Met Office. |
|[MMM-UVIndex](https://bitbucket.org/rsperezn/mmm-uvindex) |[rsperezn](https://bitbucket.org/rsperezn) |Displays the current and forecasted UV Index for a given location given its longitude and latitude. It requires a free API token from <https://www.openuv.io/>. |
|[mmm-uk-pollen-forecast](https://github.com/szech/mmm-uk-pollen-forecast) | szech |Displays pollen forecast for your area in the UK. |
|[MMM-UKTide](https://github.com/Captsi/MMM-UKTide) |Captsi |Display tidal data in British Isles with free data from UKHO/Admiralty. |
|[MMM-Vindsiden](https://github.com/erikmohn/MMM-Vindsiden) |erikmohn |Display weather data from weather stations available at vindsiden.no (Norway). |
|[MMM-WeatherGraph](https://github.com/FlatPepsi17/MMM-WeatherGraph) |FlatPepsi |Weather forecast with rain & temp graphs. Lots of options to turn on & off. Data from OpenWeatherMap API. |
|[MMM-Weather-Now](https://github.com/nigel-daniels/MMM-Weather-Now) |[nigel-daniels](https://github.com/nigel-daniels) |Simple clean display of the weather now, designed to go with MMM-3Day-Forecast. Now uses Open Weather as WeatherBit reduced the free service to an unusable level :( If you installed an older version ( < 18 Oct 2022 ), please update and get a new api key! |
|[MMM-Weather-SMHI-Hourly](https://github.com/Menturan/MMM-Weather-SMHI-Hourly) |[Menturan](https://github.com/Menturan) |Displays weather from Swedish SMHI hourly. |
|[MMM-WeatherAlerts](https://github.com/gjonesme/MMM-WeatherAlerts) | gjonesme |Displays active weather alerts provided by [OpenWeatherMap's onecall API](https://openweathermap.org/api/one-call-3#listsource). |
|[MMM-WeatherBackground](https://github.com/BrianHepler/MMM-WeatherBackground) | [Brian Hepler](https://github.com/BrianHepler) |Dynamically loaded weather image background from Unsplash. This is a plugin of other weather modules. |
|[mmm-weatherchart](https://github.com/paphko/mmm-weatherchart) |paphko |Display a weather diagram provided by yr.no. |
|[MMM-WeatherChart](https://github.com/mtatsuma/MMM-WeatherChart) |[mtatsuma](https://github.com/mtatsuma) |Display a weather forecast chart using [OpenWeather](https://openweathermap.org) API and [Chart.js](https://www.chartjs.org), an open-source library to plot data on charts. |
|[MMM-WeatherDependentClothes](https://github.com/fruestueck/MMM-WeatherDependentClothes) | [fruestueck](https://github.com/fruestueck) |Display clothing depending on the weather forecast and your personal preferences. |
|[MMM-weatherforecast](https://github.com/jharttech/MMM-weatherforecast) |jharttech |This is a new version of the weather forecast module. This one does not come as a default module. This version has been edited to allow the days of the week to span left to right, each with its own weather icon and details. Uses openweathermap.org API Key. |
|[MMM-WeatherHourlyByDay](https://github.com/dWoolridge/MMM-WeatherHourlyByDay) |[dWoolridge](https://github.com/dWoolridge) |Displays an hourly forecast table for multiple days. Allows you to specify what hours of the day to include and which forecast components will be displayed. |
|[MMM-WetterOnline ](https://github.com/bogenpirat/MMM-WetterOnline) |bogenpirat |Display weather data from WetterOnline. |
|[MMM-WH2600](https://github.com/st3v0rr/MMM-WH2600) |[st3v0rr](https://github.com/st3v0rr) |This module integrates a WH2600 System to display several statistics like temperature and humidity for all registered sensors, wind data, UV index and rain data. |
|[MMM-Windy](https://github.com/santi4488/MMM-windy) |santi4488 |Adds the windy weather map which covers the whole screen. |
|[MMM-WorldTides](https://github.com/yawnsde/MMM-WorldTides) |yawns |Displays low and high water time predictions for a given tide station, derived from worldtides.info. |
|[MMM-WWI](https://github.com/mykle1/MMM-WWI) |Mykle1 |Nope! Not World War I. It's **Weather Without Icons**. Up to the minute weather. Full weather information, yet a small footprint. |
|[MMM-YrNow](https://github.com/Yr/MMM-YrNow) |Yr |The official Yr Nowcast module for MagicMirror², which displays data from [Yr](https://www.yr.no). Nowcast data is only available for some Norwegian locations covered by the Norwegian weather radars. Yr is a weather service from the Norwegian Broadcasting Corporation and the Norwegian Meteorological Institute. |
|[MMM-YrThen](https://github.com/fmandal/MMM-YrThen) |fmandal |Displays weather forecast from [Yr](https://www.yr.no). Yr is a weather service from the Norwegian Broadcasting Corporation and the Norwegian Meteorological Institute. |

### Religion

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-DailyBibleVerse](https://github.com/arthurgarzajr/MMM-DailyBibleVerse) |Arthur Garza |Display the verse of the day from <www.biblegateway.com>. |
|[MMM-DailyBuddhismWisdom](https://github.com/anthpham/MMM-DailyBuddhismWisdom) |anthpham |Display a daily bit of Buddhist wisdom from Thich Nhat Hanh's "Your True Home". |
|[MMM-DailyPower](https://github.com/oemel09/MMM-DailyPower) |oemel09 |Display the bible verse of the day from [DailyPower](https://dailypower.oemel09.de). |
|[MMM-DailyUnreachedPeopleGroup](https://github.com/MStoltzfus/MMM-DailyUnreachedPeopleGroup) |[MStoltzfus](https://github.com/MStoltzfus) |Display the "Unreached of the Day" data from [Joshua Project](www.joshuaproject.net/pray/unreachedoftheday/today). |
|[MMM-DagelijksWoord](https://github.com/wctimmer/MMM-DagelijksWoord) |Wim Timmer |Display the **dutch** verse of the day from <www.dagelijkswoord.nl>. |
|[MMM-ELMPrayerTime](https://github.com/moinahmed001/MMM-ELMPrayerTime) |Moin Ahmed |Displays praying times from East London Mosque in London. |
|[MMM-hukamnama](https://github.com/harv-singh/MMM-hukamnama) |[harv-singh](https://github.com/harv-singh) |This module loads the latest Hukamnama from Sri Harmandir Sahib powered by the GurbaniNow API: <https://github.com/GurbaniNow/api>. |
|[MMM-IPT](https://github.com/uok825/MMM-IPT) |uok825 |Displays Islamic Prayer Times for the place you want. |
|[MMM-Losung](https://github.com/Dobherrmann/MMM-Losung) |Dobherrmann |Displays the daily bible verse from ther german “Losungstext” and the additional teaching text. |
|[MMM-MataChuan](https://github.com/Hcreak/MMM-MataChuan) |Hcreak |Chinese online godfather NM$L Sun Xiaochuan. |
|[MMM-MyPrayerTimes](https://github.com/htilburgs/MMM-MyPrayerTimes) |HTilburgs |MyPrayerTimes is a simple module, that calculate prayer times for any location around the world, based on a variety of calculation methods currently used in Muslim communities using the Aladhan API. |
|[MMM-PrayerTime](https://github.com/slametps/MMM-PrayerTime) |[Slamet PS](https://github.com/slametps) |Displays moslem praying time with Adhan recital. |
|[MMM-RandomQuranAyah](https://github.com/slametps/MMM-RandomQuranAyah) |[Slamet PS](https://github.com/slametps) |Display ayah/verse of Qur'an randomly. |
|[MMM-shabbat](https://github.com/sheyabernstein/MMM-shabbat) |SheyaBernstein |Display shabbat times for the current week and optionally hide all modules. |
|[MMM-Zmanim](https://github.com/shmulyeng/MMM-Zmanim) |shmulyeng |Displays daily Jewish calendar information. |

### Sports

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-AllsvenskanStandings](https://github.com/retroflex/MMM-AllsvenskanStandings) |retroflex|Shows the current standings of Allsvenskan (the top Swedish football league). |
|[MMM-BiathlonResults](https://github.com/grenagit/MMM-BiathlonResults) |Grena |Display the current biathlon results (World Cup and IBU Cup). |
|[MMM-CHAMPIONSQUEUE-LEADERBOARD](https://github.com/xadamxk/MMM-CHAMPIONSQUEUE-LEADERBOARD) |[xadamxk](https://github.com/xadamxk) |Displays LOL Champions Queue standings. |
|[MMM-CollegeFootballTop25](https://github.com/AdamMoses-GitHub/MMM-CollegeFootballTop25) |AdamMoses-GitHub |Displays the Top 25 College Football Teams (USA) based on the Associated Press Polling. |
|[MMM-Formula1](https://github.com/ianperrin/MMM-Formula1) |ian |Display the driver standings from the current Formula 1 season. |
|[MMM-F1](https://github.com/jupadin/MMM-F1) |[jupadin](https://github.com/jupadin) |Displays the current driver standings of the current Formula 1 season. |
|[MMM-Liquipedia-Matches](https://github.com/buxxi/MMM-Liquipedia-Matches) |buxxi |Displays current and upcoming pro matches in different e-sport games from Liquipedia (dota2, cs, lol etc). |
|[MMM-LOLESPORTS-SCHEDULES](https://github.com/xadamxk/MMM-LOLESPORTS-SCHEDULES) |[xadamxk](https://github.com/xadamxk) |Display League of Legends league schedules. |
|[MMM-LOLESPORTS-STANDINGS](https://github.com/xadamxk/MMM-LOLESPORTS-STANDINGS) |[xadamxk](https://github.com/xadamxk) |Display League of Legends league standings. |
|[MMM-MyScoreboard](https://github.com/jclarke0000/MMM-MyScoreboard) |jclarke000 |Module to display today's scores for your favourite teams across multiple sports. |
|[MMM-MyStandings](https://github.com/vincep5/MMM-MyStandings) |vincep5 |Display ESPN standings for major US Sports and international soccer leagues. |
|[MMM-NFL](https://github.com/fewieden/MMM-NFL) |fewieden |Display scores of National Football League (optional voice-control). |
|[MMM-NHL](https://github.com/fewieden/MMM-NHL) |fewieden |Display scores of National Hockey League. |
|[MMM-NBA](https://github.com/jupadin/MMM-NBA) |[jupadin](https://github.com/jupadin) |Display scores of National Basketball Association. |
|[MMM-OlympicGames](https://github.com/fewieden/MMM-OlympicGames) |fewieden |Displays the medals for olympic games. |
|[MMM-PGA](https://github.com/mumblebaj/MMM-PGA) |[mumblebaj](https://github.com/mcl8on) |Displays PGA tournaments scores. |
|[MMM-SHL](https://github.com/bureus/MMM-SHL) |bureus |Display stands of Svenska Hockey Ligan (SHL). |
|[MMM-ScottishPremierLeague](https://github.com/fewieden/MMM-ScottishPremierLeague) |fewieden |Display scottish premiere league standings. |
|[MMM-SleeperNFL](https://github.com/jackmeyer/MMM-SleeperNFL) |jackmeyer |Displays your [Sleeper](https://sleeper.com) fantasy football matchup with live updating scores. |
|[MMM-SoccerLiveScore](https://github.com/0m4r/MMM-SoccerLiveScore) |0m4r |Display live scores of your favorite soccer leagues/competitions. |
|[MMM-soccer](https://github.com/fewieden/MMM-soccer) |fewieden |Display standings from European Soccer (Football) leagues (optional voice-control). |
|[MMM-Speedway](https://github.com/LukasKlose/MMM-Speedway) |[LukasKlose](https://github.com/LukasKlose) |Display the tables of the Polish Speedway Leagues (PGE Ekstraliga, I. Liga Żużlowa , II. Liga Żużlowa). |
|[MMM-GHIN](https://github.com/C-Deck/MMM-GHIN) |[C-Deck](https://github.com/C-Deck) |Display your official USGA Ghin handicap. |
|[MMM-CricketScores](https://github.com/dsouzadrian/MMM-CricketScores) |[dsouzadrian](https://github.com/dsouzadrian) |Display cicket scores for ongoing live cricket matches. |
|[MMM-GConnect](https://github.com/tderflinger/MMM-GConnect) |[td](https://github.com/tderflinger) |Display sports data from your Garmin Connect(tm) account. |

### Utility / IOT / 3rd Party / Integration

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-ICA](https://github.com/PierreGode/MMM-ICA) |[Pierre Gode](https://github.com/PierreGode) |MMM-ICA is a module for connecting to the Swedish grocery store ICA API and get information. |
|[MMM-mmpm](https://github.com/bee-mar/MMM-mmpm) |bee-mar |Companion module for MMPM to enable hiding/showing of MagicMirror² modules. |
|[MMM-01ZM](https://github.com/rubinho101/MMM-01ZM) |rubinho101 |Display Xiaomi LYWSDCGQ 01ZM Temperature and Humidity sensor values directly AND Nova SDS011 PM Air Quality sensor data. |
|[MMM-Advent](https://github.com/Jopyth/MMM-Advent) |Jopyth |Display a candle burning down towards a specific date (e.g. an advent candle). |
|[MMM-AirbarHelper](https://github.com/ryanzor/MMM-AirbarHelper) |Ryan Cooke |Module to add touch input to your mirror using a ~$50 usb plug and play sensor. |
|[MMM-Airtable](https://github.com/yashatgit/MMM-Airtable) |Yash |Module to display tables from Airtable. |
|[MMM-AlarmClock](https://github.com/fewieden/MMM-AlarmClock) |fewieden |Alarm Clock Module (touch and non-touch). |
|[MMM-AmbientBrightnessDetection](https://github.com/eric-h-st/MMM-AmbientBrightnessDetection) |[eric-h-st](https://github.com/eric-h-st) |Ambient brightness detection and Auto-Brightness of the mirror modules accordingly. |
|[MMM-AnyList](https://github.com/codetheweb/MMM-AnyList) |codetheweb |Module to display a list from the AnyList app. |
|[MMM-API](https://github.com/juzim/MMM-Api) |JuZim |A somewhat RESTful(ish) API. |
|[MMM-AquareaSmartCloud](https://github.com/martinburheimtingstad/MMM-AquareaSmartCloud) |[martinburheimtingstad](https://github.com/martinburheimtingstad) |This module integrates with Panasonic Aquarea Smart Cloud to display data from your heat pump. |
|[MMM-ArduPort](https://github.com/Dentrax/MMM-ArduPort) |Dentrax |This module provides Arduino serial communication support with Raspberry PI. Arduino sends the sensor's data value to the module using Python. Your next favorite Plug&Play utility module. |
|[MMM-August-Lock](https://github.com/relm923/MMM-August-Lock) |relm923 |This module pulls data (lock and door status) from August Locks connected to the configured account using august-connect. |
|[MMM-birthdays](https://github.com/amitchone/MMM-birthdays) |[amitchone](https://github.com/amitchone) |A simple, lightweight birthday reminder - specified either via simple JSON file or in `config.js`. Supports multiple languages. |
|[MMM-Beestat](https://github.com/vincep5/MMM-Beestat) |vincep5 |Display Ecobee runtime data from beestat.io API. |
|[MMM-Block](https://github.com/BKeyport/MMM-Block) |[BKeyport](https://github.com/BKeyport) |Quick Module to easily move modules up or down for blank space. |
|[MMM-BluetoothDevices](https://github.com/timodejong95/MMM-BluetoothDevices) |[timodejong95](https://github.com/timodejong95) |Connecting Bluetooth devices, currently only Oral-B toothbrushes. |
|[MMM-BoschSmartHome](https://github.com/jalibu/MMM-BoschSmartHome) |[Jalibu](https://github.com/jalibu/MMM-BoschSmartHome) |A client interface for the Bosch Smart Home System. Supports rooms, Window/Door contacts, Room Climate Controls, Thermostats, Twinguards, Visualization of Temperature, Humidity and Purity, Bosch Home Connect Dishwashers, Philips Hue Bridge. |
|[MMM-BornBeforeDate](https://github.com/justjim1220/MMM-BornBeforeDate) |justjim1220 |Module request to show the date you must be born before to enter premises. |
|[MMM-Bose-Soundtouch](https://github.com/spoturdeal/MMM-Bose-Soundtouch) |Carl |Shows the music that plays on your Soundtouch. |
|[MMM-Bring](https://github.com/werthdavid/MMM-Bring) |werthdavid| Display a Bring! shopping list in a flexible view and touch support. |
|[MMM-BringList](https://github.com/rseidt/MMM-bringList) |rseidt |Display a Bring! shopping list in a tabular view. |
|[MMM-Buller](https://github.com/da4throux/MMM-Buller) |da4throux |Dynamic compliments leveraging Google Tasks. |
|[MMM-BME280](https://github.com/awitwicki/MMM-BME280) |[awitwicki](https://github.com/awitwicki) |Display temperature, humidity, and pressure readings from BME280 I2C sensor. |
|[MMM-CalDAV](https://github.com/MMRIZE/MMM-CalDAV) |MMRIZE |CalDav Parser to convert to iCal format. |
|[MMM-CalendarExt2](https://github.com/MMM-CalendarExt2/MMM-CalendarExt2) |klaernie |Extended calendar and event view. |
|[MMM-CalendarExt3](https://github.com/MMRIZE/MMM-CalendarExt3) |MMRIZE |Extended calendar and event view. |
|[MMM-CalendarExt3Agenda](https://github.com/MMRIZE/MMM-CalendarExt3Agenda) |MMRIZE |Extended calendar and event view. Show calendar as agenda. |
|[MMM-CalendarExt3Journal](https://github.com/MMRIZE/MMM-CalendarExt3Journal) |MMRIZE |Presenting events as daily/weekly journal style. |
|[MMM-CalendarExt3Timeline](https://github.com/MMRIZE/MMM-CalendarExt3Timeline) |MMRIZE |Extended calendar and event view. Show calendar timeline. |
|[MMM-CalendarExtTimeline](https://github.com/MMM-CalendarExt2/MMM-CalendarExtTimeline) |klaernie |Display current timeline schedules. This is a plugin module for `MMM-CalendarExt2`. |
|[MMM-CalendarExtMinimonth](https://github.com/MMM-CalendarExt2/MMM-CalendarExtMinimonth) |klaernie |Display mini month calendar. This is a plugin module for `MMM-CalendarExt2`. |
|[MMM-CalendarExtPlan](https://github.com/MMM-CalendarExt2/MMM-CalendarExtPlan) |klaernie |Display daily plan by criteria. This is a plugin module for `MMM-CalendarExt2`. |
|[MMM-CalendarWeek](https://github.com/heskja/MMM-CalendarWeek) |heskja |Display a weekly (n days) calendar view. |
|[MMM-HebrewCalendar](https://github.com/neshkoli/MMM-HebrewCalendar) |[neshkoli](https://github.com/neshkoli) |Hebrew calendar in monthly view. |
|[MMM-Callmonitor-Current-Call](https://github.com/armybean/MMM-Callmonitor-Current-Call) |armybean |Extension for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor). Displays the currently active call. |
|[camera](https://github.com/alexyak/camera) |alexyak |Display a webcamera video feed. |
|[MMM-CardDavBirthdaysProvider](https://github.com/ulrichwisser/MMM-CardDavBirthdaysProvider) |Ulrich Wisser |Birthday calendar from your CardDav contacts. |
|[MMM-Chart](https://github.com/MarinescuEvghenii/MMM-Chart) |MarinescuEvghenii |Chart module. This is a simple wrapper for [Chart.js](https://www.chartjs.org). |
|[MMM-chromecast](https://github.com/flo80/MMM-chromecast) |flo80 |Directly cast from the MagicMirror² server to a chromecast. |
|[MMM-CommandToNotification](https://github.com/Tom-Hirschberger/MMM-CommandToNotification) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Calls configurable scripts periodically and send the output as notification(s). |
|[MMM-ComEdPrice](https://github.com/vincep5/MMM-ComEdPrice) |vincep5 |Displays ComEd Hourly Pricing. |
|[MMM-CountDown](https://github.com/boazarad/MMM-CountDown) |boazarad |Display a count down to a date/event. |
|[MMM-Cursor](https://github.com/MarinescuEvghenii/MMM-Cursor) |MarinescuEvghenii |Display cursor when user moves mouse and hide after delay. |
|[MMM-CustomMessage](https://github.com/jpcaldwell30/MMM-CustomMessage) |jpcaldwell30 |Post a message to your mirror either by MagicMirror API post or manual update (entering text onscreen). |
|[MMM-CzechPost](https://github.com/RichieCZ/MMM-CzechPost) |RichieCZ |Display tracking information for parcels handled by Czech Post. |
|[MMM-D2L](https://github.com/berryerlouis/MMM-D2L) | lberryer |Displays information retreived from a D2L module for Linky. |
|[MMM-Daikin](https://github.com/kymeyer/MMM-daikin) | KyMeyer |Displays information retreived from a Daikin Air Conditioner Unit. |
|[MMM-DaikinAirbase](https://github.com/matt-thurling/MMM-DaikinAirbase) | matt-thurling |Forked from MMM-Daikin to work with Daikin Airbase controllers (wifi air conditioner controllers used in Australia/New Zealand regions). |
|[MMM-DailyAlarm](https://github.com/eouia/MMM-DailyAlarm) |eouia |Module for daily recurrent event alarms. |
|[MMM-DateCounter](https://github.com/alltopafi/MMM-DateCounter) |alltopafi |Shows either the time remaining to an event, or the time since an event. This module also supports having a supporting image. |
|[MMM-DiscordWatch](https://github.com/Smiche/MMM-DiscordWatch) | smiche |Display messages from discord channels. |
|[MMM-Discourse-notifications](https://github.com/jordy-u/MMM-Discourse-notifications) |jordy-u & OsinixXx |Show user notifications of a site that runs on [Discourse](https://www.discourse.org). |
|[MMM-DockerVisualizer](https://github.com/aaron64/MMM-DockerVisualizer) |aaron64 |See your docker swarm running in real time through docker-swarm-visualizer. |
|[MMM-Domoticz-ext](https://github.com/goedh452/MMM-Domoticz-ext) |goedh452 |A highly configurable module for displaying domoticz information and performing actions on Domoticz. |
|[MMM-Ecobee](https://github.com/parnic/MMM-Ecobee) |Parnic |Display data from ecobee thermostats and remote sensors. |
|[MMM-edgerouter-throughput](https://github.com/mscharl/MMM-edgerouter-throughput) |Michael Scharl |Show the interface throughput of an Ubiquity EdgeRouter. |
|[MMM-EmbedURL](https://github.com/Tom-Hirschberger/MMM-EmbedURL) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Embed one or multiple websites with there URL. |
|[MMM-EmbedYoutube](https://github.com/nitpum/MMM-EmbedYoutube) |nitpum |Embed youtube video and playlist. |
|[MMM-EnergyMonitor](https://github.com/deg0nz/MMM-EnergyMonitor) |deg0nz |Visualizes production and consumption of electrical energy in your home. Is meant to be used with solar energy converters and (optional) energy storage systems. |
|[MMM-EnphaseSolar](https://github.com/matt-thurling/MMM-EnphaseSolar) |matt-thurling |Display live data and cumulative daily totals of energy produced from an Enphase Solar system by reading data from the local Enphase gateway (firmware 7.0+). |
|[MMM-FastNotes](https://github.com/polarbearjngl/MMM-FastNotes) |polarbearjngl |Can be used for adding notes using fast and easy web interface. |
|[MMM-fbPageCounter](https://github.com/eouia/MMM-fbPageCounter) |eouia |'Likes' counter of Facebook page. |
|[MMM-FF-process-stats](https://github.com/shin10/MMM-FF-process-stats) | shin10 |Display electron process information. |
|[MMM-FF-StatsJS](https://github.com/shin10/MMM-FF-StatsJS) |shin10 |Inject Ricardo Cabello's ([mrdoob](https://github.com/mrdoob)) [stats.js](https://github.com/mrdoob/stats.js) to display FPS, MS and MEM consumption. |
|[MMM-FinParcel](https://github.com/jesmak/MMM-FinParcel) |[jesmak](https://github.com/jesmak) |Module that tracks packages from Finnish Posti and/or Matkahuolto. |
|[MMM-fitbit](https://github.com/SVendittelli/MMM-fitbit) |SVendittelli |Display your Fitbit statistics. |
|[MMM-flicio](https://github.com/nomis6432/MMM-flicio) |[nomis6432](https://github.com/nomis6432) |Send notifications to other modules with flic.io buttons. |
|[MMM-FortniteStats](https://github.com/yourdawi/MMM-FortniteStats) |Dawi |Display Fortnite Stats. |
|[MMM-AOE2-STATS](https://github.com/FabianNiehaus89/MMM-AOE2-STATS) |Fabian Niehaus |Display Age of Empire stats by player ID. |
|[MMM-FrameLight](https://github.com/RaspiManu/MMM-FrameLight) |RaspiManu |Controlling an RGB-LED strip around a smart mirror with or without touch input. It provides features for static background lighting, highly customizable effects on notifications and party lighting. |
|[MMM-FreeBox-Monitor](https://github.com/tataille/MMM-FreeBox-Monitor) |tataille |Display data from your FreeBox v6 server (Revolution) from the french ISP free. |
|[MMM-FRITZ-Box-Callmonitor-py3](https://github.com/drtorchwood/MMM-FRITZ-Box-Callmonitor-py3) |drtorchwood |FRITZ!Box Callmonitor. Display an alert when someone is calling and offers a call history. |
|[MMM-FroelingConnect](https://github.com/eckonator/MMM-FroelingConnect) |[Eckonator](https://github.com/eckonator) |The module builds charts to your FRÖLING pellet boiler based on data from the FRÖLING Connect API. Inspiration and code base comes from [TA2k/ioBroker.froeling](https://github.com/TA2k/ioBroker.froeling). |
|[MMM-fronius](https://github.com/peteyjaym/MMM-fronius) |peteyjaym |Fronius Solar Module. Display data from a Fronius Solar Inverter. |
|[MMM-Fronius2](https://github.com/deg0nz/MMM-Fronius2) |deg0nz |Displays data from a Fronius Solar Inverter, supports auto-off inverters and can be used as a data source for [MMM-EnergyMonitor](https://github.com/deg0nz/MMM-EnergyMonitor). |
|[MMM-FTP-image](https://github.com/jboucly/MMM-FTP-image) |[jboucly](https://github.com/jboucly) |Displays images from an FTP server with a display delay. |
|[MMM-GamepadEvents](https://github.com/victor-paumier/MMM-GamepadEvents) |victor-paumier |Use Gamepad to send event of exec a command. |
|[MMM-GCP](https://github.com/da4throux/MMM-GCP) |da4throux|Track your GCP (Google Cloud Platform) activity. |
|[MMM-GmailFeed](https://github.com/shaneapowell/MMM-GmailFeed) |shaneapowell|Show a list of unread gmails. |
|[MMM-GoogleBirthdaysProvider](https://github.com/PalatinCoder/MMM-GoogleBirthdaysProvider) |PalatinCoder |Integrate your Google Contact's birthdays in the MagicMirror² calendar. |
|[MMM-GoogleDocs-Notes](https://github.com/No3x/MMM-GoogleDocs-Notes) |[No3x](https://github.com/No3x) |Display notes from a Google Doc. |
|[MMM-googlemaps](https://github.com/sp4ceman/MMM-googlemaps) |sp4ceman |Displays a google map of an origin and destination. |
|[MMM-GoogleShoppingList](https://github.com/Gismo150/MMM-GoogleShoppingList) |Gismo150 |Display a google shoppinglist items. |
|[MMM-GoogleTasks](https://github.com/jayked/MMM-GoogleTasks) |jayked |Display Google Tasks. |
|[MMM-GoogleTasks](https://github.com/themox/MMM-GoogleTasks) |themox |Updated Google Tasks display module. |
|[MMM-GoogleTasks](https://github.com/spydersoft-consulting/MMM-GoogleTasks) | [Spydersoft Consulting](https://github.com/spydersoft-consulting/) | Google Tasks with Planned View. |
|[MMM-GoogleSheets](https://github.com/ryan-d-williams/MMM-GoogleSheets) |ryan-d-williams |Display Google Sheets data. Highly customizable. |
|[MMM-gpsd](https://github.com/brentpabst/MMM-gpsd) |[brentpabst](https://github.com/brentpabst) |Display real-time GPS data from GPSD. |
|[MMM-GPIO-Notifications](https://github.com/Tom-Hirschberger/MMM-GPIO-Notifications) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Send notifications based on GPIO events. Can be used as PIR module and with rotary encoders. |
|[MMM-GrafanaChart](https://github.com/SvenSommer/MMM-GrafanaChart) |SvenSommer|Display a diagram generated by Grafana. |
|[MMM-HTTPRequestDisplay](https://github.com/Eunanibus/MMM-HTTPRequestDisplay) |Eunanibus |Display XML data from a HTTP response. |
|[MMM-HabiticaStats](https://github.com/delightedCrow/MMM-HabiticaStats) |delightedCrow, ArrayOfFrost |Display your an overview of your [Habitica](https://habitica.com) player stats. |
|[MMM-hass](https://github.com/aserramonner/MMM-HASS) |aserramonner |An alternate home-assistant integration. |
|[MMM-HideAll](https://github.com/Snille/MMM-HideAll) |[Snille](https://github.com/Snille) |Module to hide everything on screen. With a lot of features and customizations. |
|[MMM-Hive](https://github.com/flick116/MMM-Hive) |flick116 |Displays Hive (British Gas) inside / outside temperature. |
|[MMM-HomeAssistant](https://github.com/zuo000/MMM-HomeAssistant) |[zuo000](https://github.com/zuo000) |HomeAssistant frontend module using HA REST API, including Light, Switch, Sensor. |
|[MMM-homeassistant-sensors](https://github.com/leinich/MMM-homeassistant-sensors) |leinich |Display information from Home Assistant using the home assistant REST API. |
|[MMM-homeassistant-sensors](https://github.com/Snille/MMM-homeassistant-sensors) |[Snille](https://github.com/Snille) |Fork of leinich module. Many new features added. Display information from Home Assistant using the home assistant REST API. |
|[MMM-HomeAssistant-Touch](https://github.com/mathewmeconry/MMM-HomeAssistant-Touch) |[mathewmeconry](https://github.com/mathewmeconry) |Displays information from HomeAssistant via Rest API. Litens for State changes with Websockets. Touch control for Entities. |
|[MMM-HomeAssistantDisplay](https://github.com/wonderslug/MMM-HomeAssistantDisplay) |[WonderSlug](https://github.com/wonderslug) |Displays information from Home Assistant using Home Assistant Templates to render any HTML you want for the module. Includes support for Material Design Icons, Websockets for fast updating, and auto reconnect on Home Assistant restarts. Allows you to show or hide a whole module based on a Home Assistant Template as well. |
|[MMM-HomeAutomationNotifications](https://github.com/john3300/MMM-HomeAutomationNotifications) |[john3300](https://github.com/john3300) |Displays notifications sent with a simple HTTP POST request. |
|[MMM-HomeConnect](https://github.com/djerik/MMM-HomeConnect) |[djerik](https://github.com/djerik) |Shows status such as remaining program time of your Home Connect appliances. |
|[MMM-Homematic](https://github.com/Sickboy78/MMM-Homematic) |[Sickboy78](https://github.com/Sickboy78) |Shows values and warnings from HomeMatic smart home components and system variables as text and/or icons. Highly flexible and customizable design. |
|[MMM-Homematic-Rooms](https://github.com/JFWenisch/MMM-Homematic-Rooms) |[JFWenisch](https://github.com/JFWenisch) |Requests device information from the HomeMatic CCU and displays them grouped by the assigned room. |
|[MMM-Homematic-Thermostats](https://github.com/spitzlbergerj/MMM-Homematic-Thermostats) |[spitzlbergerj](https://github.com/spitzlbergerj) |Shows values from HomeMatic smart home radiator and wall thermostats. |
|[MMM-Home-Presence](https://github.com/tomgroenwoldt/MMM-home-presence) |[tomgroenwoldt](https://github.com/tomgroenwoldt) |Monitors reachability of local IP addresses. |
|[MMM-Hover](https://github.com/dancj/MMM-Hover) |dancj |Connects to HoverLabs hover gesture detector and can raise notifications on swipes and taps. |
|[MMM-HRS-PickupPlan](https://github.com/maan75/MMM-HRS-PickupPlan) |[Martin Andreassen](https://github.com/maan75) |Module to display upcoming pickup dates for garbage in the Norwegian municipalities of Harstad, Narvik, Evenes, Gratangen, Ibestad, Kvæfjord, Lavangen and Tjeldsund. |
|[mmm-hue-lights](https://github.com/michael5r/mmm-hue-lights) |[michael5r](https://github.com/michael5r) |Display the status of your Philips Hue lights and light groups. Supports multiple view types and modes. |
|[MMM-Hue](https://github.com/MitchSS/MMM-Hue) |MitchSS |Display the status of groups or lights in your Philips Hue setup. |
|[MMM-Hue-Controller](https://github.com/gueguet/MMM-Hue-Controller) |[gueguet](https://github.com/gueguet) |This module allows you to control your Philips Hue lights with simple buttons. |
|[MMM-Hue-Controller-2](https://github.com/jboucly/MMM-Hue-Controller-2) |[jboucly](https://github.com/jboucly) |Module lists your Hue light and allows complete interaction. |
|[MMM-HVIEW-Snapshot](https://github.com/coderpussy/MMM-HVIEW-Snapshot) |[c0d3rpu55y](https://github.com/coderpussy) |Display a snapshot from your H.View security camera. |
|[MMM-iCal-ToDo](https://github.com/nixnuex/MMM-iCal-ToDo) |nixnuex |Display non-completed ToDos from an iCal source like CalDAV or the Task App in ownCloud or Nextcloud. |
|[MMM-iCloud-Client](https://github.com/bitte-ein-bit/MMM-iCloud-Client) |Bitte-ein-Bit |Load iCloud addressbook and provide birthday iCal feed for calendar module and addressbook for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor). |
|[MMM-IconDisplayer](https://github.com/wiedsee/MMM-IconDisplayer) |wiedsee|Show an icon according to a MagicMirror² notification. |
|[MMM-iFrame](https://github.com/alberttwong/MMM-iFrame) |alberttwong |A simple way to add an iFrame of any web content. Supports multiple URLs and will rotate between them. Works with static pages or streams like Nest Cam, D-Link Cameras, Twitch.tv, YouTube and more. |
|[MMM-iFrame-GSlides](https://github.com/jharttech/MMM-iFrame-GSlides) |jharttech |Module to add an iFrame of a published Google Slides Presentation. |
|[MMM-iFrame-Ping](https://github.com/AgP42/MMM-iFrame-Ping) |[AgP42](https://github.com/AgP42) |An iFrame module to display any web content to your MagicMirror² (including YouTube, IP cameras, etc.). Several functionalities like auto-refresh, Ping the URL before to display it and last update time display. See also [MMM-SmartWebDisplay](https://forum.magicmirror.builders/topic/9750/mmm-smartwebdisplay-display-web-contents-including-youtube-on-your-mm). |
|[MMM-IntelligentOctopus](https://github.com/ianmccon/MMM-IntelligentOctopus) |ianmccon |Displays energy usage history for your Octopus Energy account. For use if you are on the Intelligent Octopus tarrif. Based on MMM-OctoMon. |
|[internet-monitor](https://github.com/BrianHepler/internet-monitor) |BrianHepler |Display internet statistics such as strength and speed information. |
|[MMM-IOTStatus](https://github.com/aduyng/MMM-IOTStatus) |aduyng |Show my Smartthings Home automation device status using firebase realtime database. |
|[MMM-ioBroker](https://github.com/ioBroker/MMM-ioBroker) |Bluefox |Display ioBroker values. |
|[MMM-ip](https://github.com/fewieden/MMM-ip) |fewieden |Display IPv4/IPv6 Network Address. |
|[MMM-IPCam](https://github.com/RedNax67/MMM-IPCam) |RedNax67 |Display ipcam feed. |
|[MMM-ISY](https://github.com/shbatm/MMM-ISY) |shbatm |Display status of lights and variables on a floor plan connected to an ISY-994i Device. |
|[MMM-json](https://github.com/DanielHabenicht/MMM-json) |danielhabenicht|Display data from any JSON source. |
|[MMM-JsonValue](https://github.com/c-klinger/MMM-JsonValue) |c-klinger|Display data from any Web/REST API that return JSON. |
|[MMM-JSONStatusChecker](https://github.com/shbatm/MMM-JSONStatusChecker) |shbatm |Display a True/False status from any JSON source (e.g. VPN Connected/Disconnected). |
|[MMM-Jeedom](https://github.com/prysme01/MMM-Jeedom) |prysme| Display values from Home automation software [JEEDOM](https://www.jeedom.com). |
|[MMM-jitsi](https://github.com/nomis6432/MMM-jitsi) |[nomis6432](https://github.com/nomis6432) |Jitsi meet IFrame integration. |
|[MMM-JsonGraph](https://github.com/timdows/MMM-JsonGraph) |Timdows |Creates a SVG bar chart based on a list gathered from a JSON request. |
|[MMM-JsonTable](https://github.com/timdows/MMM-JsonTable) |Timdows |Creates a table filled by a list gathered from a JSON request, and puts all variables of the object in its own table column. |
|[MMM-KeyBindings](https://github.com/shbatm/MMM-KeyBindings) |shbatm |A module for getting bluetooth remote control and keyboard inputs. |
|[MMM-Keypress](https://github.com/ItsMeBrille/MMM-Keypress) |[ItsMeBrille](https://github.com/ItsMeBrille) |A module for sending notifications to other modules based on keys pressed. |
|[KeyDisplayed](https://github.com/l0b5ter/KeyDisplayed) |MJØD |Use the keyboard to open and close a popupwindow in the MagicMirror². Like lets say using the "q" key will open a popupwindow on MagicMirror's webpage. Using the iFrame to display web content. |
|[MMM-Koket-by-Sodexo](https://github.com/Alvinger/MMM-Koket-by-Sodexo) |Alvinger|Replaced by MMM-Mashie-Skolmat! Show school lunch menus from Köket by Sodexo (based on MMM-Skolmaten with different source for menus). |
|[MMM-LCDControl](https://github.com/Txukie/MMM-LCDControl) |Txukie |Turns on or off a device connected to GPIO (in my case, an LCD screen) based on the input of a PIR device. Integrates nicely with MMM-Assistant (for voice control) and MMM-TelegramBot (for Telegram control). |
|[MMM-LEDStripControl](https://github.com/Tom-Hirschberger/MMM-LEDStripControl) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |A module to control the color (and pong game parameters) of led strips via MQTT. |
|[MMM-Live-Stream-TV](https://github.com/mcintyrehh/MMM-Live-Stream-TV) |[mcintyrehh](https://github.com/mcintyrehh) |Display HLS live feeds with Arduino powered channel changing. |
|[MMM-LKY-TIC](https://github.com/djey47/MMM-LKY-TIC) |[djey47](https://github.com/djey47) |Module to display info about home power supply - FRANCE TELEINFO ENEDIS. |
|[MMM-LocalVideoPlayer](https://github.com/RayTCosgrove/MMM-LocalVideoPlayer) |RayTCosgrove|A lightweight local video player. |
|[MMM-Loxone](https://github.com/idoodler/MMM-Loxone) |idoodler| MMM-Loxone connects to your Loxone Miniserver and lets it communicate to your MagicMirror². |
|[MMM-MacAddressScan](https://github.com/doctorfree/MMM-MacAddressScan) |[doctorfree](https://github.com/doctorfree) |A module which determines the status of devices on the network based on their MAC address. It can also look up devices by IP addresses or hostnames. This module is an enhanced clone of the excellent MMM-NetworkScanner module by [Ian Perrin](https://github.com/ianperrin). |
|[MMM-MailMessage](https://github.com/Unclearogre/MMM-MailMessage) |[Uncle Roger](https://github.com/Unclearogre)|Send messages to be displayed on your MagicMirror via e-mail. |
|[MMM-Mashie-Skolmat](https://github.com/Alvinger/MMM-Mashie-Skolmat) |Alvinger|Show school lunch menus from Mashie.com. (based on MMM-Skolmaten with different source for menus). |
|[MMM-Mattermost](https://github.com/O5ten/MMM-Mattermost) |O5ten|Show specific messages from mattermost chat. (Similar to MMM-SlackAnnouncements, but not bound to a specific channel). |
|[MMM-max](https://github.com/mirko3000/MMM-max) |mirko3000 |Displays the status of you MAX! radiator thermostats via the MAX! cube gateway. |
|[MMM-MensaMax](https://github.com/fuerst/MMM-MensaMax) |[fuerst](https://github.com/fuerst) |Show the menu of german school lunch service provider MensaMax. |
|[MMM-MHZ19](https://github.com/awitwicki/MMM-MHZ19) |[awitwicki](https://github.com/awitwicki) |Display CO2 readings from MH-Z19 sensor. |
|[MMM-MicrosoftToDo](https://github.com/thobach/MMM-MicrosoftToDo) |thobach |Displays your Microsoft To Do tasks on your mirror. |
|[MMM-MieleAtHome](https://github.com/SAR71/MMM-MieleAtHome) |ViDiBi |Displays the status of you Miele@Home Devices. |
|[MMM-MinecraftServer](https://github.com/ItsMeBrille/MMm-MinecraftServer) |[ItsMeBrille](https://github.com/ItsMeBrille) |Display Minecraft server status and shows list of active players. |
|[MMM-Modulebar](https://github.com/Snille/MMM-Modulebar) |[Snille](https://github.com/Snille) |Add touch buttons for showing/hiding other modules. |
|[MMM-ModuleHandler](https://github.com/ahmedwab/MMM-ModuleHandler) |[ahmedwab](https://github.com/ahmedwab) |An application that adds and removes any desired modules found on this website. |
|[MMM-MonthlyCalendar](https://github.com/kolbyjack/MMM-MonthlyCalendar) |kolbyjack |Display your calendar events in a monthly calendar view. |
|[MMM-moonraker](https://github.com/btastic/MMM-moonraker) |[btastic](https://github.com/btastic) |Moonraker API integration for Klipper powered 3D printers. |
|[MMM-MotionDisplay](https://github.com/pjestico/MMM-MotionDisplay) |[PJestico](https://github.com/pjestico) |Display motion detected by your security camera. |
|[MMM-MPR121](https://github.com/PatriceG/MMM-MPR121) |PatriceG |Connects multiple touch (capacitive) buttons via a MPR121 touch controller to send notifications to other modules (based on MMM-Buttons). |
|[MMM-qnapDownloadStation](https://github.com/flick116/MMM-qnapDownloadStation) |flick116 |Displays downloads from Download Station running on a QNAP NAS. |
|[MMM-MQTTbridge](https://github.com/Tom-Hirschberger/MMM-MQTTbridge) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |A powerful module that subscribes to MQTT broker and read/send MQTT messages and MM Notifications with a lot of individual setup/rules. Allows you to integrate MM into smart home like Home Assistant. Powerful automation with structured Noti and MQTT dictionaries rules (e.g. one mqtt message could trigger many predefined noti, and one mm-noti could trigger different predefined mqtt messages). |
|[MMM-MQTT](https://github.com/ottopaulsen/MMM-MQTT) |ottopaulsen |A module that subscribes topics from MQTT message queues, and displays the payload values in a table, with configurable labels. |
|[MMM-MQTT](https://github.com/jupadin/MMM-MQTT) |[jupadin](https://github.com/jupadin) |Display received MQTT messages from a MQTT-Broker. |
|[MMM-MQTTbind](https://github.com/janm84/MMM-MQTTbind) |Janm84 |A module to subscribe to MQTT topics and forward the payload (as it is) as notification and vice versa. Features QoS, Clean Session, Retained Messages and Shortcuts. |
|[MMM-MQTT-Publisher](https://github.com/cybex-dev/MMM-MQTT-Publisher) |cybex-dev |MM Module that publishes notifications with any payload (messages, values, etc) sent via received by `sendNotification()` method to specified topics on MQTT Broker(s). |
|[MMM-MQTTfloorplan](https://github.com/DMailMan/MMM-MQTTfloorplan) |DMailMan |A module that subscribes to topics from MQTT message queues, and displays the sensor results on a floor plan of your house. |
|[MMM-Memo](https://github.com/schnibel/MMM-Memo) |schnibel |Add one to many memo notes ("post-it look & feel"). Content is manageable through HTTP get requests. |
|[MMM-MotionDetector](https://github.com/rejas/MMM-MotionDetector) |rejas |Camera based motion detector that turns of your display after a while, updated fork of alexyaks version. |
|[MMM-Multimonth](https://github.com/BKeyport/MMM-Multimonth) |[BKeyport](https://github.com/BKeyport) |Display multiple mini-calendars at the same time (actively maintained). |
|[MMM-MusicOnDemand](https://github.com/ptrk95/MMM-MusicOnDemand) |Ptrk95 |Play music with deezer on a browser in the background. |
|[MMM-MyCalendar](https://github.com/jclarke0000/MMM-MyCalendar) |Jeff Clarke |Same functionality as the default Calendar app but different display formatting. |
|[MMM-mycroft-bridge](https://github.com/oenstrom/MMM-mycroft-bridge) |oenstrom |A module that connects to the Mycroft messagebus. |
|[MMM-mycroft-wakeword](https://github.com/smartgic/MMM-mycroft-wakeword) |[Smart'Gic](https://github.com/smartgic) |When a Mycroft AI wake word is detected, an image is displayed and when the recording is done the image disappears. |
|[MMM-MyGarbage](https://github.com/htilburgs/MMM-MyGarbage) |HTilburgs |Displays your Custom Garbage Calendar. |
|[MMM-MyMonthlyCalendar](https://github.com/htilburgs/MMM-MyMonthlyCalendar) |htilburgs |Display a compact monthly calendar view. |
|[MMM-MySenseHat](https://github.com/framboise-pi/MMM-MySenseHat) |[framboise-pi](https://github.com/framboise-pi) |Raspberry Pi SenseHat Module. Show sensors values, display pixelart and more. |
|[MMM-MyWastePickup](https://github.com/jclarke0000/MMM-MyWastePickup) |Jeff Clarke |Displays your schedule for Toronto curb-side waste collection. |
|[MMM-MysqlQuery](https://github.com/ralberth/MMM-MysqlQuery) |ralberth |Run a SQL SELECT against a MySQL database and display the results in an HTML table. |
|[MMM-ObjectBlocks](https://github.com/jimmykh/MMM-ObjectBlocks) |jimmykh |Module to talk to Arduino two-way via web-socket and ObjectBlocks platform. |
|[MMM-RecyclingCalendar](https://gitlab.com/FatTony404/MMM-RecyclingCalendar) |[FatTony404](https://gitlab.com/FatTony404) |Displays recycling calendar data from Stadt Zürich, Switzerland. |
|[MMM-MyStudyLife](https://github.com/ethanpartida/MMM-MyStudyLife) |Ethan Partida |Displays upcoming classes, tasks and exams from the [My Study Life](https://www.mystudylife.com) app and website. |
|[MMM-MyWordsRandomed](https://github.com/framboise-pi/MMM-MyWordsRandomed) |[framboise-pi](https://github.com/framboise-pi) |Display sentences built with randomed words. |
|[MMM-nagios](https://github.com/qistoph/MMM-nagios) |qistoph |A MagicMirror² Module for Nagios. |
|[MMM-NatureRemo](https://github.com/mtatsuma/MMM-NatureRemo) |[mtatsuma](https://github.com/mtatsuma) |Displays sensor data collected by [Nature Remo](https://en.nature.global) devices. |
|[MMM-NearCompliments](https://github.com/semox/MMM-NearCompliments) |semox |Uses HC-SR04 sensors to measure distance and display compliments if USER_PRESENCE is detected by MMM-PIR-Sensor and user is near the MagicMirror². |
|[MMM_ncdeck](https://github.com/motey/MMM_ncdeck) |motey |Viewer for Nextcloud Deck app decks. |
|[MMM-neoomAPI](https://github.com/MartinLoidolt/MMM-neoomAPI) |[Martin Loidolt](https://github.com/MartinLoidolt) |Display your photovoltaic statistics from neoom. |
|[mmm-nest-cameras](https://github.com/michael5r/mmm-nest-cameras) |[michael5r](https://github.com/michael5r) |Displays your [Nest](https://www.nest.com) cameras on your MagicMirror² and gives you the option to show either live streams or constantly-updated snapshots. |
|[mmm-nest-status](https://github.com/michael5r/mmm-nest-status) |[michael5r](https://github.com/michael5r) |Displays both your [Nest](https://www.nest.com) thermostats and protect smoke detectors. Supports multiple designs & sizes. |
|[MMM-Netatmo-Presence](https://github.com/AgP42/MMM-Netatmo-Presence) |[AgP42](https://github.com/AgP42) |Display live snapshot of Netatmo Presence and Welcome cameras and an events timeline of all your Netatmo Presence cameras. |
|[MMM-Netatmo-Thermostat](https://github.com/overflOw11/MMM-Netatmo-Thermostat) |overflOw11 |Netatmo thermostat module. |
|[MMM-NetworkScanner](https://github.com/spitzlbergerj/MMM-NetworkScanner) |[spitzlbergerj](https://github.com/spitzlbergerj) |Display the status of devices on the network based on their MAC address with nice columnview. |
|[MMM-NewsFeedTicker](https://github.com/justjim1220/MMM-NewsFeedTicker) |justjim1220 |Mod of the default newsfeed module - shows the logo and scrolls the headlines and brief description across the screen like those seen on the news channels. |
|[MMM-NextCloud-Tasks](https://github.com/starlingfire/MMM-NextCloud-Tasks) |Starlingfire |Displays ToDo list(s) from NextCloud Tasks app. |
|[MMM-NextEvent](https://github.com/cure/MMM-NextEvent) |cure |Display a count down to the next event from [MMM-CalendarExt2](https://github.com/MMM-CalendarExt2/MMM-CalendarExt2). |
|[next-train-transilien](https://github.com/trizome/next-train-transilien) |[trizome](https://github.com/trizome) | Next trains / RER transilien (SNCF) Ile-de-France from a station. |
|[MMM-NoteTaker](https://github.com/joanaz/MMM-NoteTaker) |joanaz |Display your notes stored by Alexa skill [Note Taker](https://github.com/joanaz/AS-NoteTaker). |
|[MMM-Notion](https://github.com/choffmann/MMM-Notion) |[choffmann](https://github.com/choffmann) |Display your Notion database. |
|[octomirror-module](https://github.com/shbatm/octomirror-module) |DongerZonnie & shbatm|View & Control an OctoPrint 3d Printer Server Instance. |
|[MMM-octoprint](https://github.com/btastic/MMM-octoprint) |[btastic](https://github.com/btastic) |Octoprint API integration. |
|[MMM-Online-State](https://github.com/Legion2/MMM-Online-State) |[Legion2](https://github.com/Legion2) |Displays the network connection availability of the browser. |
|[MMM-OnSpotify](https://github.com/Fabrizz/MMM-OnSpotify) |[Fabrizz](https://github.com/Fabrizz) |Highly customizable module that displays what you are listening to in Spotify. Compatible with MMM-LiveLyrics and DynamicTheming. |
|[MMM-openhabfloorplan](https://github.com/paphko/mmm-openhabfloorplan) |paphko |Show lights and window states on a floorplan of an openhab server. |
|[MMM-OpenHAB-Items](https://github.com/hggh/MMM-OpenHAB-Items) |hggh |Show OpenHAB Items (label, values) in a list. Also supports touchscreen to toggle Switches or use RollerShutter items. |
|[MMM-openhabQuickWatch](https://github.com/steve415/MMM-openhabQuickWatch) |steve415 |Display item states from openhab. |
|[MMM-OpenSprinkler](https://github.com/johnny-co/MMM-OpenSprinkler) |[johnny-co](https://github.com/johnny-co) |Display OpenSprinkler lawn care station and programs. |
|[MMM-OpenTherm](https://github.com/RedNax67/MMM-OpenTherm) |RedNax67 |Display information from your OpenTherm gateway. |
|[MMM-OctoMon](https://github.com/christopherpthomas/MMM-OctoMon) |ChrisThomas |Displays energy usage history for your Octopus Energy account. |
|[MMM-PageReader](https://github.com/dgburr/MMM-PageReader) |dgburr |Loads a website and highlights each sentence in turn (timer or event-driven). |
|[MMM-Parcel](https://github.com/martinkooij/MMM-Parcel) |martinkooij |Glance over your parcel deliveries on your mirror, track your shipments. >700 couriers supported (Integrating via Tracktry.com (free) or AfterShip.com (paid & legacy free)). Various layout options depending on your need. With auto translate feature to your language. |
|[MMM-ParticleStatus](https://github.com/NickEngmann/MMM-ParticleStatus) |[NickEngmann & yummypasta](https://github.com/NickEngmann) |Display Particle.io device data. |
|[MMM-PC-Stats](https://github.com/mykle1/MMM-PC-Stats) |mykle1 |A module to get system stats from a PC board. Supports multiple core CPU's. |
|[MMM-Peloton](https://github.com/chicohernando/MMM-Peloton) |[chicohernando](https://github.com/chicohernando) |This will show you your Peloton information to keep you motivated to achieve your goals. |
|[MMM-PhilipsHue](https://github.com/mumblebaj/MMM-PhilipsHue) |[mumblebaj](https://github.com/mumblebaj) |Module to grab the status of your lights from your Hue Bridge with some updated features to display status of lights or groups. |
|[MMM-Plenticore](https://github.com/eckonator/MMM-Plenticore) |[eckonator](https://github.com/eckonator) |The module connects to the API of the KOSTAL Plenticore inverter and reads the current data and brings it to the output. |
|[phone-notification-mirror](https://github.com/ronny3050/phone-notification-mirror) |ronny3050 |Displays and alerts mirror users on new phone notifications. |
|[MMM-Pins](https://github.com/ptrbld/mmm-pins) |PtrBld |Triggers any specified rpi pins with different trigger notifications. All messages will be registered with the MMM-Remote Module automatically. It can also play sounds using MMM-Sounds module when a pin is toggled. |
|[MMM-PIR-Sensor-Lite](https://github.com/grenagit/MMM-PIR-Sensor-Lite) |Grena |A module managing monitor with PIR motion sensor (automatic standby when presence isn't detected). |
|[MMM-PIR-Sensor](https://github.com/MarcLandis/MMM-PIR-Sensor) |MarcLandis |This module can monitor a PIR motion sensor and put your mirror to sleep if nobody uses it. |
|[MMM-Pir](https://github.com/bugsounet/MMM-Pir) |bugsounet|After a configurated time without any user interaction the display will turn off and hide all modules for economy mode.It will wake up with a PIR sensor. [Maintained]. |
|[MMM-pihole-stats](https://github.com/sheyabernstein/MMM-pihole-stats) |SheyaBernstein |Display stats from Pi-Hole DNS ad blocking. |
|[MMM-PimaticFloorplan](https://github.com/marcelwinh/MMM-PimaticFloorplan) |marcelwinh|Show lights and window states on a floorplan given from a pimatic server. |
|[MMM-Pinfo](https://github.com/SalekurPolas/MMM-Pinfo) |[Salekur Rahaman](https://github.com/SalekurPolas) |Informational module to display mirror information like Raspberry Pi model, unique serial number, network information, IPv4, IPv6, MAC address, OS information, CPU information, and more. |
|[MagicMirror-Ping-Module](https://github.com/CFenner/MagicMirror-Ping-Module) |CFenner |Display the mirrors connection status. |
|[MMM-ping](https://github.com/fewieden/MMM-ping) |fewieden |Display status from website/ip's. |
|[MMM-PiTemp](https://github.com/ckoutavas/MMM-PiTemp) |ckoutavas |MMM-PiTemp works in conjunction with MagicMirror² and tells you the temperature of your raspberry pi's CPU. If the temperature is ever greater than 85 degrees then the pi shuts down. |
|[MMM-Plantower](https://github.com/gimdh/MMM-Plantower) |[gimdh](https://github.com/gimdh) |Displays air quality readings from Plantower PMSx003 series sensors. |
|[MMM-portscan](https://github.com/Wanztwurst/MMM-portscan) |Wanztwurst |Track the status of your services with opened/closed ports. |
|[MMM-Postnord](https://github.com/bureus/MMM-Postnord) |bureus |Automatically track and trace PostNords letters, parcels and pallets with your phone number or email. |
|[MMM-Powerwall](https://github.com/MikeBishop/MMM-Powerwall) |MikeBishop |Display status of Tesla Powerwall & Tesla vehicle charging. |
|[PiDisplaySleep](https://github.com/RpDp-git/PiDisplaySleep) |RpDp-git |A python script that puts your display to sleep, if your smartphone/smartwatch is not connected to the WiFi network. |
|[MMM-PrometheusAlerts](https://github.com/spydersoft-consulting/MMM-PrometheusAlerts) |[SpyderSoft Consulting](https://github.com/spydersoft-consulting) |Display Prometheus Alerts. |
|[MMM-Property-Managed](https://github.com/stewartmckee/MMM-Property-managed) |Property Managed |Integrates with landlord management site Property Managed to display upcoming actions. |
|[MMM-Profilepicture](https://github.com/Snille/MMM-Profilepicture) |[Snille](https://github.com/Snille) |A module for adding a background picture to the current profile. |
|[MMM-PushBulletNotifications](https://github.com/basknol/MMM-PushBulletNotifications) |basknol |Display notifications from phone and PC and control your mirror using Pushbullet (API). |
|[MMM-QRCode](https://github.com/MarinescuEvghenii/MMM-QRCode) |MarinescuEvghenii |Show QRCode image of encoded text. |
|[MMM-QR-Remote-Link](https://github.com/JasonVonKrueger/MMM-QR-Remote-Link) |Roger Poore |Display a QR code with a link to a local module. |
|[MMM-Ring](https://github.com/DustinBryant/MMM-Ring) |Dustin Bryant |Displays a video stream of your Ring doorbell when someone rings your doorbell. |
|[MMM-RPI-LED](https://github.com/idoodler/MMM-RPI-LED) |idoodler| Control the built in LEDs of your Raspberry Pi. |
|[MMM-RSS-FEED](https://github.com/Taolanoz/MMM-RSS-FEED) |taolanoz |Display any RSS feed. |
|[MMM-RTSPStream](https://github.com/shbatm/MMM-RTSPStream) |shbatm |Show RTSP video stream(s) from one or more security cameras. |
|[MMM-RTSPtoWeb](https://github.com/shbatm/MMM-RTSPtoWeb) |shbatm |Viewing IP cameras RTSP stream in real time using WebRTC technology. |
|[MMM-RemoteCompliments](https://github.com/mitchelltmarino/MMM-RemoteCompliments) |mitchelltmarino |Provides seamless integration with Google Drive™ to display compliments and images from Drive. |
|[MMM-RepoStats](https://gitlab.com/khassel/MMM-RepoStats) |[karsten13](https://gitlab.com/karsten13) |Shows repository statistics for DockerHub, GitHub and GitLab. |
|[MMM-RepRapFirmware](https://github.com/arirobinson/MMM-RepRapFirmware) |[arirobinson](https://github.com/arirobinson) |Display live info from your 3D printer running [RepRapFirmware](https://github.com/dc42/RepRapFirmware). This firmware is mainly used on [Duet3D control boards (Duet Wifi & Ethernet)](https://www.duet3d.com). |
|[MMM-RescueTime](https://github.com/Duske/MMM-RescueTime) |Duske |Show your daily time spent using your digital devices with [RescueTime](https://www.rescuetime.com). |
|[MMM-Rest](https://github.com/Tuxdiver/MMM-Rest) |Tuxdiver |Fetching REST data and display them on the mirror. |
|[MMM-RingAlarm](https://github.com/parnic/MMM-RingAlarm) |Parnic |Display status and allow arming/disarming of a Ring alarm system. |
|[MMM-Roomba980](https://github.com/relm923/MMM-Roomba980) |relm923 |Display status of local Roomba. |
|[MMM-ROVA-trashcalendar](https://github.com/jeroenpeters1986/MMM-ROVA-trashcalendar) |[jeroenpeters1986](https://github.com/jeroenpeters1986) |Module which shows when and which type of trash will be collected by Dutch garbage service ROVA. |
|[MMM-RubbishCollection](https://github.com/nikobix/MMM-RubbishCollection) |[nikobix](https://github.com/nikobix) |Module to skim council website and extract rubish collection times. |
|[Shelly-HT](https://github.com/Medve01/Shelly-HT) |[Medve](https://github.com/Medve01) |Display data from 1 Shelly HT sensor. |
|[MMM-Shelly-PM](https://github.com/stefanjacobs/MMM-Shelly-PM) |[stefanjacobs](https://github.com/stefanjacobs) |Display data from 1 Shelly PM sensor, forked and modified by [Shelly-HT](https://github.com/Medve01/Shelly-HT). |
|[MMM-TRV-WastePlan](https://github.com/reidarw/MMM-TRV-WastePlan) |[reidarw](https://github.com/reidarw) |Module for showing the waste plan for your destination in Trondheim, Norway. |
|[MMM-PostDelivery-Norway](https://github.com/reidarw/MMM-PostDelivery-Norway) |[reidarw](https://github.com/reidarw) |Module for showing showing the next post delivery day for your zip code in Norway. |
|[MMM-ScreenLogic](https://github.com/parnic/MMM-ScreenLogic) |Parnic |Module to read data from a Pentair ScreenLogic pool system. |
|[MMM-Screen-Powersave-Notification](https://github.com/Tom-Hirschberger/MMM-Screen-Powersave-Notification) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Screensaver module which shuts the screen off if USER_PRESENCE is not received within specified timeout. Can be used as PIR module in combination with [MMM-GPIO-Notifications](https://github.com/Tom-Hirschberger/MMM-GPIO-Notifications). |
|[MMM-SE-Reputation](https://github.com/ChielChiel/MMM-SE-Reputation) |[ChielChiel](https://github.com/ChielChiel) |Display your reputation of a StackExchange site (such as StackOverflow). |
|[MMM-Selfie](https://github.com/Txukie/MMM-Selfie) |Txukie |Takes a Selfie with an official Raspberry Pi Cam and can publish it to Facebook or Twitter. Needs API keys. Integrates nicely with MMM-Assistant (for voice control) and MMM-TelegramBot (for Telegram control). |
|[MMM-Selfieshot](https://github.com/BrianHepler/MMM-Selfieshot) |[Brian Hepler](https://github.com/BrianHepler) |Taking a Selfie with USB cam. |
|[MMM-Seneye](https://github.com/Si-Hill/MMM-Seneye) |Si-Hill|Connects to the Seneye Aquarium Monitor API and displays water parameters from the most recent test data. |
|[MMM-SensorGateway](https://github.com/mattileh/MMM-SensorGateway) |Mattileh |This module enables having live sensor data without touching the Pi hardware by utilizing the BLE advertisment beacons from sensors and routing that live info into MagicMirror² platform. |
|[MMM-ServerStatus](https://github.com/XBCreepinJesus/MMM-ServerStatus) |[CreepinJesus](https://github.com/XBCreepinJesus) |A module to check the up/down status of servers/devices on your network. |
|[MMM-Serial-Notifications](https://github.com/Tom-Hirschberger/MMM-Serial-Notifications) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |A module to send notifications based on messages received via one/multiple serial devices. |
|[MMM-ServiceViewer](https://github.com/cybex-dev/MMM-ServiceViewer) | [cybex-dev](https://github.com/cybex-dev) |Displays all Bonjour/Avahi services on your local network in a readable format, also allowing some interaction with the services, works well with [XMMM-Xdg-Open](https://github.com/cybex-dev/MMM-XDG-OPEN). |
|[MMM-ShairportMetadata](https://github.com/surekap/MMM-ShairportMetadata) |surekap |Integrate Apple AirTunes/Airplay metadata coming via shairport-sync into the MagicMirror². Does not work with video or mirroring. |
|[MMM-ShellyEMMeter](https://github.com/mgarrix/MMM-ShellyEMMeter) |[mgarrix](https://github.com/mgarrix) |Display data from Shelly EM sensor. |
|[MMM-ShellyPlus-HT](https://github.com/IoT-Coder/MMM-ShellyPlus-HT) |[IoT-Coder](https://github.com/IoT-Coder) |Display data from Shelly+ HT sensor. Forked from Shelly-HT for Gen2 device Shelly Plus HT. |
|[MMM-ShipmentTracking](https://github.com/fewieden/MMM-ShipmentTracking) |fewieden |Display your shipment tracking status. |
|[MMM-SimpleLogo](https://github.com/frdteknikelektro/MMM-SimpleLogo) |frdteknikelektro |Simply displays logo with local image file path or url. |
|[MMM-Skolmaten](https://github.com/retroflex/MMM-Skolmaten) |retroflex|Show school lunch menus in Sweden from skolmaten.se. |
|[MMM-Slack2](https://github.com/Jupter1/MMM-Slack2) |Jupter1 |Cycles through the newest messages of a Slack channel. |
|[MMM-SlackAnnouncements](https://github.com/Monkeyanator/MMM-SlackAnnouncements) |Hacker Home MTV |Post announcements to your mirror from a designated Slack channel. |
|[MMM-SleepWake](https://github.com/sdetweil/MMM-SleepWake) |sdetweil |Module that uses an external source for motion detection, like a web camera . |
|[MMM-Smappee](https://github.com/CFenner/MMM-Smappee) |CFenner |Module to integrate [Smappee](https://www.smappee.com)s smart home energy consumption monitor. |
|[MMM-SmartWebDisplay](https://github.com/AgP42/MMM-SmartWebDisplay) |[AgP42](https://github.com/AgP42) |An iFrame module to display web content (including YouTube, IP cameras, etc.). Several rotating URL, autorefresh and remote control of the URL to display, Next/Prev/Play/Stop. [MMM-SmartWebDisplay forum](https://forum.magicmirror.builders/topic/9750/mmm-smartwebdisplay-display-web-contents-including-youtube-on-your-mm). |
|[MMM-Solar](https://github.com/tkrywit/MMM-Solar) |tkrywit |Display statistics from your Enphase Energy microinverter PV system. |
|[MMM-SolarEdge](https://github.com/st3v0rr/MMM-SolarEdge) |[st3v0rr](https://github.com/st3v0rr) |Display live data and statistics from your SolarEdge inverter system. PV and optional battery support. |
|[MMM-SolarEdge](https://github.com/bertieuk/MMM-SolarEdge) |bertieuk |Display statistics from your SolarEdge PV inverter system. |
|[MMM-SolarEdge](https://github.com/pizidavi/MMM-SolarEdge) |pizidavi |Displays, updated every minute, the energy produced, used and received/released to the grid by your SolarEdge System. |
|[MMM-SolarEdgeLite](https://github.com/jeroenpeters1986/MMM-SolarEdgeLite) |[jeroenpeters1986](https://github.com/jeroenpeters1986) |Display simple statistics from your SolarEdge (based on bertieuk). |
|[MMM-Solarman](https://github.com/utzl/MMM-Solarman) |utzl |Display statistics from the Solarman API, e.g. from Bosswerk PV inverter. |
|[MMM-SnmpIntSpeed](https://github.com/irsheep/MMM-SnmpIntSpeed) |irsheep |Uses SNMP to display bandwidth usage from a network device interface. |
|[MMM-Sonos](https://github.com/CFenner/MMM-Sonos) |CFenner |Display the currently playing track of your Sonos system. |
|[MMM-Sonos](https://github.com/tbouron/MMM-Sonos) |[tbouron](https://github.com/tbouron) |Module that displays playing tracks on your Sonos network. |
|[MMM-Sonos](https://github.com/Snille/MMM-Sonos) |[Snille](https://github.com/Snille) |A fork of CFenners module with new features. It's used to display informations about the currently playing songs on your Sonos system. |
|[MMM-StatusPageIo](https://github.com/spydersoft-consulting/MMM-StatusPageIo) |[Spydersoft Consulting](https://github.com/spydersoft-consulting) |Display incidents and component status from a StatusPage.io site. |
|[MMM-StopwatchTimer](https://github.com/Klettner/MMM-StopwatchTimer) |[Klettner](https://github.com/Klettner) |Display an alert-style timer or stopwatch. Controllable via notifications or the [MM-Remote](https://github.com/Klettner/MM-Remote) android app. |
|[MMM-StorH](https://github.com/SkogDev/MMM-StorH) |SkogDev |A shopping list module for users of the StorH app. |
|[MMM-Strava](https://github.com/ianperrin/MMM-Strava) |ianperrin |Display your activity data from [Strava.com](https://www.strava.com). |
|[MMM-SunnyPortal](https://github.com/linuxtuxie/MMM-SunnyPortal) |linuxtuxie |Display the current, monthly and yearly power output of your SunnyPortal Solar Panels.(<https://www.sunnyportal.com>). |
|[MMM-SweepClock](https://github.com/mumblebaj/MMM-SweepClock) |[mumblebaj](https://github.com/mumblebaj) |Display a classic railway clock. |
|[MMM-Growatt](https://github.com/mumblebaj/MMM-Growatt) |[mumblebaj](https://github.com/mumblebaj) |Display data from Growatt Inveter. Support multiple Growatt Inverter types. |
|[MMM-Growatt-Stats](https://github.com/mumblebaj/MMM-Growatt-Stats) |[mumblebaj](https://github.com/mumblebaj) |Display status data from Growatt Inveter. Support multiple Growatt Inverter types. Made to work in conjunction with [MMM-Growatt](https://github.com/mumblebaj/MMM-Growatt) or independently. |
|[MMM-EskomSePush](https://github.com/mumblebaj/MMM-EskomSePush) |[mumblebaj](https://github.com/mumblebaj) |Display loadshedding schedule data for the South African users. |
|[MMM-GasMonitor](https://github.com/mumblebaj/MMM-GasMonitor) |[mumblebaj](https://github.com/mumblebaj) |Monitor your gas tank level on your mirror. |
|[MMM-Swipe](https://github.com/mochman/MMM-Swipe) |mochman |Uses 2 HC-SR04 ultrasonic sensors to determing hand position to produce a "Swipe Left", "Swipe Right", or "Press". |
|[MMM-synology-ds](https://github.com/Thlb/MMM-synology-ds) |Thlb |Display Synology Download Station tasks. |
|[MMM-SynologySurveillance](https://github.com/Tom-Hirschberger/MMM-SynologySurveillance) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Display the video streams of cameras connected to your Synology Disc Stations and control their positions. |
|[MMM-syslog](https://github.com/paviro/MMM-syslog) |paviro |API for sending notifications to your mirror. |
|[MMM-SystemMonitor](https://github.com/btastic/MMM-SystemMonitor) |[btastic](https://github.com/btastic) |Shows system stats similar to MMM-SystemStats. |
|[MMM-SystemStats](https://github.com/BenRoe/MMM-SystemStats) |BenRoe |Shows Raspberry Pi system stats like CPU temperature, free Ram, System load, and Uptime. |
|[MMM-SystemTemperature](https://github.com/MichMich/mmm-systemtemperature) |MichMich |Display your Raspberry Pi's processor temperature. |
|[MMM-Tado](https://github.com/WouterEekhout/MMM-Tado) |[WouterEekhout](https://github.com/WouterEekhout) | Module for your Tado Smart Thermostat. |
|[MMM-TelegramCommands](https://github.com/doctorfree/MMM-TelegramCommands) |[doctorfree](https://github.com/doctorfree) |Creates and manages Telegram commands to control a MagicMirror² via the MirrorCommandLine tools. MMM-TelegramCommands requires the installation and configuration of the [MMM-TelegramBot](https://github.com/bugsounet/MMM-TelegramBot) module and the [MirrorCommandLine](https://gitlab.com/doctorfree/MirrorCommandLine) suite of command line utilites for the MagicMirror². |
|[MMM-temp-ds18b20](https://github.com/Thlb/MMM-temp-ds18b20) |Thlb |Display DS18B20 sensor's temperature. |
|[MMM-TFL-Arrivals](https://github.com/ryck/MMM-TFL-Arrivals) |MMM-TFL-Arrivals |This module gets real time arrival predictions for specifc stops using the TfL API. |
|[MMM-Thingiverse](https://github.com/appdevelopmentandsuch/MMM-Thingiverse) |appdevelopmentandsuch |View the latest popular things on Thingiverse. |
|[MMM-Tibber](https://github.com/ottopaulsen/MMM-Tibber) |ottopaulsen |Show electricity related data for Tibber customers. Shows power, prices, consumption, voltage, current and more. |
|[MMM-TitanSchoolMealMenu](https://github.com/evanhsu/MMM-TitanSchoolMealMenu) |evanhsu |Retrieves school meal menus from the Titan Schools API (family.titank12.com). |
|[MMM-Todoist](https://github.com/cbrooker/MMM-Todoist) |CBrooker |Displays your todos from Todoist. |
|[MMM-toggle-by-mqtt](https://github.com/moejetz/mmm-toggle-by-mqtt) |moejetz |Shows/hides modules and turns on/off hdmi display based on mqtt command. |
|[MMM-Toon](https://github.com/MichMich/MMM-Toon) |MichMich |A module for the Toon Thermostat. |
|[MMM-Touch](https://github.com/gfischershaw/MMM-Touch) |gfischershaw |Module for universal touch gesture commander using touchscreen. |
|[MMM-TouchButton](https://github.com/Tom-Hirschberger/MMM-TouchButton) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Add clickable buttons to send notifications or run commands. |
|[MMM-TPLink](https://github.com/slametps/MMM-TPLink) |[Slamet PS](https://github.com/slametps) |Display the status of TPLink lights/plugs in your local network. |
|[MMM-TranslatedMessages](https://github.com/ahmedwab/MMM-TranslatedMessages) |[ahmedwab](https://github.com/ahmedwab) |The MMM-Display a given list of messages translated to language inputted. |
|[MMM-Trello](https://github.com/Jopyth/MMM-Trello) |Jopyth |This module can show [Trello](https://trello.com) cards on your mirror. |
|[MMM-TuyaSL](https://github.com/slametps/MMM-TuyaSL) |[Slamet PS](https://github.com/slametps) |Display the status of smarthome devices based on Tuya IoT-Platform (managed by SmartLife app). |
|[mmm-udr](https://github.com/crimsonclyde/mmm-udr) |CrimsonClyde |Display own events in default compliments module style. |
|[MMM-UniFi-Voucher](https://github.com/bacherd/MMM-UniFi-Voucher) |bacherd |Displays UniFi hotspot vouchers. |
|[MMM-updateFromStdOut](https://github.com/msteinkogler/MMM-updateFromStdOut) |msteinkogler |Display temperature readings from a USB DVB-T stick acting as a 433Mhz SDR, receiving input from a cheap wireless weather sensor (GT-WT-01). |
|[MMM-uptimerobot](https://github.com/mrVragec/MMM-uptimerobot) |mrVragec |Display monitor data (online/offline detection) from <https://uptimerobot.com/>. |
|[MMM-uptimekuma](https://github.com/MikeBishop/MMM-uptimekuma) |MikeBishop |Display monitor data (online/offline detection) from selfhosted <https://github.com/louislam/uptime-kuma>. |
|[MMM-UserPresenceToMQTT](https://github.com/olexs/MMM-UserPresenceToMQTT) |olexs |Publish USER_PRESENCE from PIR or motion detector modules to MQTT, allowing to use the mirror as a smart home presence sensor. |
|[MMM-VartaESS](https://github.com/deg0nz/MMM-VartaESS) |deg0nz |Displays data from Varta Energy Storage Systems and can be used as data source for [MMM-EnergyMonitor](https://github.com/deg0nz/MMM-EnergyMonitor). |
|[MMM-ValuesByNotification](https://github.com/Tom-Hirschberger/MMM-ValuesByNotification) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Display the values of messages of notifications. Titles, icons, reformatting and parsing are supported. |
|[MMM-vCard2Calendar](https://github.com/n-gao/MMM-vCard2Calendar) |[n-gao](https://github.com/n-gao) |Enables you to display birthdays from a contacts via a vCard. |
|[MMM-VietNamEventsCalendar](https://github.com/phungorquan/MMM-VietNamEventsCalendar) |[phungorquan](https://github.com/phungorquan) |Display your google calendar, VietNam or your country events and your personal events. |
|[MMM-VUB-Resto](https://github.com/OscarVsp/MMM-VUB-Resto) |Oscar Vsp |Get the menu of day of the VUB restaurant (Vrije Universiteit Brussel). Based on MMM-json. |
|[MMM-WatchDog](https://github.com/MichMich/MMM-WatchDog) |MichMich |Keeps an eye on your UI and quits app in case the UI crashes. If you combine this with the PM2 process manager, MM2 will automaticly restart after a UI failure. |
|[MMM-Wattvision](https://github.com/vincep5/MMM-Wattvision) |vincep5 |Displays energy consumption from Wattvision. |
|[MMM-WestBerksBinDay](https://github.com/hdurdle/MMM-WestBerksBinDay) |hdurdle|Displays next refuse and recycling collections for West Berkshire (UK) houses based on Unique Property Reference Number. |
|[MMM-WebView](https://github.com/Iketaki/MMM-WebView) |[Iketaki](https://github.com/Iketaki) |Embed any web pages by using a webview instead of an iframe. |
|[MMM-Widget](https://github.com/ulrichwisser/MMM-Widget) |ulrichwisser |Inserting, evaluating, excuting external web widgets on MM. |
|[MMM-WiFiPassword](https://github.com/TeraTech/MMM-WiFiPassword) |TeraTech |Displays WiFi password and QRCode. |
|[MMM-wordnik](https://github.com/SVendittelli/MMM-wordnik) |Vendittelli |Get the word of the day, its definition, and origin. |
|[MMM-Worldclock](https://github.com/BKeyport/MMM-Worldclock) |[BKeyport](https://github.com/BKeyport) & eouia |Fully supported version of worldclock. |
|[MMM-WS281X-Server](https://github.com/coderpussy/MMM-WS281X-Server) |c0d3rpu55y |Have ws2812 LEDs on your mirror with [RPI-WS2812-Server](https://github.com/tom-2015/rpi-ws2812-server). |
|[MMM-Xdg-Open](https://github.com/cybex-dev/MMM-XDG-OPEN) | [cybex-dev](https://github.com/cybex-dev) |Opens a file, URL, etc using default applications for a particular MIME, all done by using the [Notification Mechanism](https://github.com/michMich/MagicMirror/wiki/notifications). |
|[MMM-xiaomi](https://github.com/mirko3000/MMM-xiaomi) |mirko3000 |Integrate temperature and humidity from your xiaomi smarthome system. |
|[MMM-Yeelight](https://github.com/slametps/MMM-Yeelight) |[Slamet PS](https://github.com/slametps) |Display the status of Yeelight bulbs in your local network. |
|[MMM-YouLess2](https://github.com/eckonator/MMM-YouLess2) |[Eckonator](https://github.com/eckonator) |This module reads from a YouLess energy meter in your network to display a gauge of realtime energy usage information. It´s a optimized fork from QNimbus first module. |
|[MMM-YouLess](https://github.com/QNimbus/MMM-YouLess) |QNimbus |This module reads from a YouLess energy meter in your network to display realtime energy usage information. |
|[MMM-YouTubeWebView](https://gitlab.com/doctorfree/MMM-YouTubeWebView) |[doctorfree](https://github.com/doctorfree) |Embed YouTube videos and playlists using the Electron webview tag rather than an iframe. May assist access to YouTube videos blocked in an iframe. |
|[mmm-zabbix-alerts](https://github.com/spectroman/mmm-zabbix-alerts) |Spectroman |Show the status of triggers from Zabbix via API calls. |
|[MMM-Transmission](https://github.com/nikxif/MMM-Transmission) |[nikxif](https://github.com/nikxif) |Connect to the Transmission BitTorrent client and display current torrent list information. |
|[MMM-SimpleNotifyTrashDay](https://github.com/sabo10o29/MMM-SimpleNotifyTrashDay) |[sabo10o29](https://github.com/sabo10o29) |Shows trash days with simple setup. |
|[MMM-Timetagger](https://github.com/tderflinger/MMM-Timetagger) |TD| Shows the latest hours tracked by the time tracking application Timetagger. |
|[MMM-Growatt](https://github.com/dekinet/MMM-Growatt) |dekinet |Simple display for data from a Growatt solar panel inverter. |

### Entertainment / Misc

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-1-Second-A-Day](https://github.com/GaryLChew/MMM-1-Second-A-Day) | [GaryLChew](https://github.com/GaryLChew) and [Kyle-Stadelmann](https://github.com/Kyle-Stadelmann) |Record daily 1-second-clips and automatically generate a 1-second-a-day video of your life. |
|[mmm-amazon-photos](https://github.com/sthuber90/mmm-amazon-photos) |sthuber90 |Amazon Photos as background images. |
|[MMM-AmLich](https://github.com/diyeverythingvn/MMM-AmLich) |CuongNV |Am Lich - Lunar Date - Vietnamese Language. |
|[anniversarymodule](https://github.com/marcomerens/anniversarymodule) |marcomerens |Show a table of upcoming birthdays for a list of people you provided. Nice not to forget birthdays. |
|[MMM-ATM](https://github.com/mykle1/MMM-ATM) |Mykle1 |Another Trivia Module? Really? |
|[MMM-AoC](https://github.com/JonasTriki/MMM-AoC) | [JonasTriki](https://github.com/JonasTriki) |Displays a private leaderboard in Advent of Code. |
|[MMM-ApexLegends](https://github.com/retroflex/MMM-ApexLegends) |retroflex|Shows stats (level, kills and global rank) for players of Apex Legends. |
|[MMM-APOD](https://github.com/grenagit/MMM-APOD) |Grena |Display the last Astronomy Picture Of the Day (APOD). This is an evolution of MMM-nasaastropic : supports image and video and display title, description and copyright. |
|[MMM-Astrology](https://github.com/cowboysdude/MMM-Astrology) |Cowboysdude |Displays daily, weekly or monthly horoscopes for MM2. |
|[MMM-Astronauts](https://github.com/mykle1/MMM-Astronauts) |Mykle1 |A rotation of astronauts that are currently in space and the spacecraft they are on. |
|[MMM-AvfallshentingOslo](https://github.com/blixhavn/MMM-AvfallshentingOslo) |Blixhavn |A module to show the next waste pickup dates for any address in Oslo, Norway. |
|[MMM-BinaryClock](https://github.com/nikobix/MMM-BinaryClock) |Nikobix |Simple Binary Clock. |
|[MMM-BlaguesAPI](https://github.com/pcurt/MMM-BlaguesAPI) |[pcurt](https://github.com/pcurt) |Module that shows french jokes from the BlaguesAPI <https://www.blagues-api.fr>. |
|[MMM-BMI](https://github.com/mykle1/MMM-BMI) |Mykle1 |Body Mass Index Calculator. For those seeking separation or divorce. |
|[MMM-BackgroundSlideshow](https://github.com/darickc/MMM-BackgroundSlideshow) |darickc |Show fullscreen slideshow in background from images in a local folder. Great for a photo frame. |
|[MMM-BrawlStars](https://github.com/retroflex/MMM-BrawlStars) |retroflex|Shows stats (level, trophies and victories) for players of mobile game Brawl Stars. |
|[MMM-Brewdog](https://github.com/jsteel715/MMM-Brewdog) |jsteel715 |Displays information about beers available from Brewdog. |
|[MMM-Bob-Ross](https://github.com/Veldrovive/MMM-Bob-Ross) |Veldrovive |Spice up your life with a happy little painting and video of the man himself. |
|[MMM-BoredDaily](https://github.com/CptMeetKat/MMM-BoredDaily) |[CptMeetKat](https://github.com/CptMeetKat) |Display ideas for when you're bored to keep your boring life fresh. |
|[MMM-Canteen](https://github.com/KristjanESPERANTO/MMM-Canteen) |KristjanESPERANTO |Show meals from canteens (Germany and Switzerland). |
|[MMM-CARDS](https://github.com/mykle1/MMM-CARDS) |Mykle1 |Play 5 Card Stud Poker against your mirror. |
|[MMM-CECControl](https://github.com/nischi/MMM-CECControl) |Nischi |Send Notification to this module to turn TV over HDMI on or off. |
|[MMM-Chess-Daily](https://github.com/nout-kleef/MMM-Chess-Daily) |[nout-kleef](https://github.com/nout-kleef) |Display your chess.com games on your mirror (chess skills optional!). |
|[MMM-Chuck-Norris](https://github.com/toddsantoro/MMM-Chuck-Norris) |[Todd Santoro](https://toddsantoro.com) |Displays a random Chuck Norris fact using a free public API. |
|[MMM-CivitAI](https://github.com/Andoramb/MMM-CivitAI) |andoramb|Display AI generated images from CivitAI. |
|[MMM-ClashofClans-Player](https://github.com/AdmiralMurtho/MMM-ClashofClans-Player) |[AdmiralMurtho](https://github.com/AdmiralMurtho) |This module show you the name, trophies and clan of an player. |
|[MMM-Clash-Royale](https://github.com/ianperrin/MMM-Clash-Royale) |ian |Display random Clash Royale decks. |
|[MMM-ClashRoyaleChests](https://github.com/chicohernando/MMM-ClashRoyaleChests) |[chicohernando](https://github.com/chicohernando) |This will show you your upcoming chests to open in ClashRoyale. |
|[MMM-Clockinese](https://github.com/mykle1/MMM-Clockinese) |Mykle1 |A simple analog clock module using Chinese numbers. |
|[MMM-CloneWarsQuotes](https://github.com/macd2point0/MMM-CloneWarsQuotes) |macd2point0 |Module displays a random intro quote from *The Clone Wars* television series, seasons 1-6. |
|[MMM-Cocktails](https://github.com/mykle1/MMM-Cocktails) |Mykle1 |How to make all kinds of mixed drinks - Instructions, ingredients and images. |
|[MM-concert-calendar](https://github.com/muilpp/MM-concert-calendar) | [muilpp](https://github.com/muilpp) |Shows concerts around you of the bands you listen to the most. |
|[MMM-CountEvents](https://github.com/MMRIZE/MMM-CountEvents) |MMRIZE |Countdown or countup for events. |
|[MMM-CountUP](https://github.com/bibaldo/MMM-CountUP) |bibaldo |Shows a progressive counter from a specific date. |
|[MMM-CoupleDays](https://github.com/wiesty/MMM-CoupleDays) |[wiesty](https://github.com/wiesty) |Module that displays the number of days, weeks, months, and years since a specified date, serving as a romantic reminder for couples 💌. Can also be used for Birthdays 📆. |
|[MMM-Cronixie](https://github.com/timophey/MMM-Cronixie) |[timophey](https://github.com/timophey) |Virtual model of physical Cronixie (Led Nixie) clock. |
|[MMM-CyanideHappiness](https://github.com/werthdavid/MMM-CyanideHappiness) |werthdavid| Displays the daily Cyanide&Happiness Comic. |
|[MMM-Dad-Jokes](https://github.com/brucetony/MMM-Dad-Jokes) |brucetony |Simple display of dad jokes from icanhazdadjoke.com. |
|[MMM-DailyACVillager](https://github.com/Nickiroo/MMM-DailyACVillager) |[Nickiroo](https://github.com/Nickiroo) |Displays a random AC villager with a picture and some traits. Inspired by MMM-DailyPokemon. |
|[MMM-DailyDilbert](https://github.com/andrecarlucci/MMM-DailyDilbert) |andrecarlucci |Displays the daily Dilbert strip. |
|[MMM-DailyPokemon](https://github.com/NolanKingdon/MMM-DailyPokemon) |Nolan Kingdon|Displays a random Pokemon, it's type, and stats daily. |
|[DailyXKCD](https://github.com/Blastitt/DailyXKCD) |Blastitt |Displays the daily XKCD web comic. |
|[MMM-DateOnly](https://github.com/grabenhenrich/MMM-DateOnly) |grabenhenrich |Shows the date without a clock (if you have one in another place). |
|[MMM-DigClock](https://github.com/justjim1220/MMM-DigClock) |justjim1220 |modified defult clock showing only the digital part. |
|[MMM-DigitalAlarmClock](https://github.com/justjim1220/MMM-DigitalAlarmClock) |justjim1220 |A vintage-style Digital Alarm Clock integrating MMM-DigClock and MMM-AlarmClock. |
|[MMM-Dreambox](https://github.com/Ax-LED/MMM-Dreambox) |AxLED|Connect a Dreambox or a Enigma2 Receiver (like VU or VU+) to MagicMirror² and stream stations via omxplayer. |
|[MMM-Dribbble](https://github.com/marcobiedermann/MMM-dribbble) |marcobiedermann |Module which shows the latest popular [dribbble](https://dribbble.com) shots. |
|[mmm-dropbox](https://github.com/michael5r/mmm-dropbox) |michael5r |Takes images from a Dropbox folder, scales & formats them nicely, and then displays them in organized rows. |
|[MMM-DropboxPictures](https://github.com/MMRIZE/MMM-DropboxPictures) |MMRIZE |Presenting Pictures from Dropbox (Successor of MMM-DropboxWallpaper). |
|[MMM-EARTH](https://github.com/mykle1/MMM-EARTH) |Mykle1 |Watch the sunlit side of Earth as it rotates. |
|[MMM-EOL](https://github.com/mykle1/MMM-EOL) |Mykle1 |The Encyclopedia of Life. |
|[MMM-EasyPix](https://github.com/KristjanESPERANTO/MMM-EasyPix) |KristjanESPERANTO |The easiest way to show pictures on your mirror. |
|[MMM-EventHorizon](https://github.com/mykle1/MMM-EventHorizon) |Mykle1 |Simple countdown timer for events. Birthdays, weddings, anniversaries, vacations, etc. |
|[MMM-EveryNews](https://github.com/themox/MMM-EveryNews) |themox |Over 30,000 News sources! Up to 10 at once. Simplified addition to your config entry. |
|[MMM-EyeCandy](https://github.com/mykle1/MMM-EyeCandy) |Mykle1 |Add some EyeCandy to your mirror. You can even choose your own local images or internet images. |
|[MMM-FF-digital-rain](https://github.com/shin10/MMM-FF-digital-rain) |shin10 |Wake up, $USER... A module giving you the cyberpunk feeling in the morning that you deserve. The Matrix has you... |
|[MMM-FF-Evan-Roth-Red-Lines](https://github.com/shin10/MMM-FF-Evan-Roth-Red-Lines) |shin10 |Display Evan Roth's artwork "Red Lines" (2018) and participate in it's p2p ring. If you wonder what it is or why it's important, head to [www.redlines.network](https://www.redlines.network) or check out installations and talks on [youtube](https://www.youtube.com/results?search_query=evan+roth+red+lines). |
|[MMM-FF-Genius-Lyrics](https://github.com/shin10/MMM-FF-Genius-Lyrics) |shin10 |This module complements the [MMM-Spotify module](https://github.com/skuethe/MMM-Spotify) and listens for it's song info notifications to automatically fetch the lyrics for the currently playing song. API key required. |
|[MMM-FF-tenor-gif](https://github.com/shin10/MMM-FF-tenor-gif) |shin10 |Display random gifs by topic from [tenor](https://tenor.com). API key required. |
|[MMM-FF-XKCD](https://github.com/shin10/MMM-FF-XKCD) |shin10 |Show latest, random or your favourite [XKCD](https://xkcd.com) comic. Navigate by events and read on where you left yesterday. |
|[MMM-FMI](https://github.com/mykle1/MMM-FMI) |Mykle1 |Find My iPhone tells you the location of your iPhone and sends loud, beeping tones, even when muted. |
|[MMM-Face-Reco-DNN](https://github.com/nischi/MMM-Face-Reco-DNN) |Nischi |All new version of Face Recognition with Open CV 4.1 and Deep Neural Network. |
|[MMM-Faces](https://github.com/njwilliams/MMM-Faces) |njwilliams|Yet Another Facial Recognition system, with admin tooling to make all the AI/ML easy to maintain and supporting hardware acceleration. |
|[MMM-Face-Recognition-SMAI](https://github.com/EbenKouao/MMM-Face-Recognition-SMAI) |[EbenKouao](https://github.com/EbenKouao) |This module allows you to access profiles using face recognition. This works on the back of OpenCV face recognition module. Program this script to control applicances e.g. Smart Plugs, or lights based on an individual's face profile being recognized. |
|[MMM-Face-Multi-User-Recognition-SMAI](https://github.com/jimbydude/MMM-Face-Multi-User-Recognition-SMAI) |[jimbydude](https://github.com/jimbydude) |This is a fork of Ebens module above. This version can handle multi-user and uses MMM-Face-Reco-DNN to hide/show modules based on user logged in. |
|[MMM-Facial-Recognition-OCV3](https://github.com/normyx/MMM-Facial-Recognition-OCV3) |normyx |Modified version of the above PaViRo one that works with OpenCV 3.3+, where training tools is merge in one project and code simplifications. |
|[MMM-Facial-Recognition](https://github.com/paviro/MMM-Facial-Recognition) |PaViRo |Facial recognition and module swapping based on the current user. |
|[MMM-Fish](https://github.com/nigel-daniels/MMM-Fish) |[nigel-daniels](https://github.com/nigel-daniels) |Shows a fish every day, fish is good for you :) |
|[MMM-Flickr](https://github.com/kapsolas/MMM-Flickr) |kapsolas |Load last 20 images posted to user's Flickr photostream to mirror and animate them. API key required. |
|[MMM-FlipClock](https://github.com/MarcLandis/MMM-FlipClock) |MarcLandis |A classic flip clock that is powered by the awesome [flip plugin](https://pqina.nl/flip). |
|[MMM-Fortnite](https://github.com/retroflex/MMM-Fortnite) |retroflex|Shows Fortnite players' stats (score, matches played and kills). |
|[MMM-Fortune](https://github.com/mykle1/MMM-Fortune) |Mykle1 |A fortune cookie for your MagicMirror². |
|[MMM-FSAPI](https://github.com/MarcLandis/MMM-FSAPI) |MarcLandis |Show what is playing on your Frontier Silicon powered radio. |
|[MMM-germanwordclock](https://github.com/alexBeuth/MMM-germanwordclock) |alexBeuth |Displays a Word Clock written in German. |
|[MMM-Globe](https://github.com/LukeSkywalker92/MMM-Globe) |LukeSkywalker92 |Displays live image of our planet. |
|[MMM-GoogleDriveSlideShow](https://github.com/clegallic/MMM-GoogleDriveSlideShow) |clegallic |Slideshow of photos stored in Google Drive. |
|[MMM-GooglePhotos](https://github.com/hermanho/MMM-GooglePhotos) |hermanho |Image gallery or wallpaper with your Google Photos account. |
|[MMM-GoogleCast](https://github.com/ferferga/MMM-GoogleCast) |ferferga |See what's playing in your Google Cast device. |
|[MMM-HappyHours](https://github.com/aleckeller/MMM-HappyHours) |aleckeller |A module that finds and displays local happy hours. |
|[MMM-History](https://github.com/cowboysdude/MMM-History) |Cowboysdude |Displays History that happened on today's date. |
|[MMM-HolidayLights](https://github.com/justjim1220/MMM-HolidayLights) |justjim1220 |Modified from cowboydude's MMM-Xmas for different holidays, events, et.al. |
|[MMM-horoscope](https://github.com/morozgrafix/MMM-horoscope) |MMM-horoscope |Displays Daily Horoscope. |
|[MMM-HumanCalendar](https://github.com/mykle1/MMM-HumanCalendar) |Mykle1 |A different kind of calendar. |
|[MMM-HumanClock](https://github.com/mykle1/MMM-HumanClock) |Mykle1 |A different kind of clock. |
|[MMM-Insults](https://github.com/mykle1/MMM-Insults) |Mykle1 |Alternative to the compliments module. |
|[MMM-IronManGIF](https://github.com/2hdlockness/MMM-IronManGIF) |[2hdlockness](https://github.com/2hdlockness) |Nice gifs on the theme of "IronMan". |
|[MMM-ISS-Live](https://github.com/KristjanESPERANTO/MMM-ISS-Live) |KristjanESPERANTO |Displays live video from the International Space Station. |
|[MMM-ISS](https://github.com/mykle1/MMM-ISS) |Mykle1 |Know when the International Space Station is visible from your location. Can be seen with the naked eye. |
|[MMM-ISS](https://github.com/daterrell/MMM-ISS) |daterrell |Display International Space Station fly-overs in your area. |
|[MMM-SpaceX](https://github.com/koxm/MMM-SpaceX) |koxm |Show the previous and upcoming launches of SpaceX rockets. |
|[MMM-SpaceLaunchNow](https://github.com/koxm/MMM-SpaceLaunchNow) |koxm |Show the previous and upcoming launches of any rocket, bases on SpaceLaunchNow API. |
|[MMM-ITCH-IO](https://github.com/Xanthus1/MMM-ITCH-IO) |[Xanthus1](https://github.com/Xanthus1) |Displays recently featured and highly rated free games from <https://itch.io>. |
|[MMM-ImageFileWatcher](https://github.com/basknol/MMM-ImageFileWatcher) |basknol |Displays an image for a period of time when added/uploaded to a directory. |
|[MMM-ImageSlideshow](https://github.com/AdamMoses-GitHub/MMM-ImageSlideshow) |AdamMoses-GitHub |Displays images one-at-a-time from local folders. |
|[MMM-WebHookAlerts](https://github.com/PjTewkesbury/MMM-WebHookAlerts) |PJTewkesbury-GitHub |Displays HTTP POST webhook notifications on screen and supports templates for alert message formatting. |
|[MMM-PlexSlideshow](https://github.com/PjTewkesbury/MMM-PlexSlideshow) |PJTewkesbury-GitHub |Displays images in the background one at a time, pulling the images from a PLEX Media Server. |
|[MMM-ImagesPhotos](https://github.com/roramirez/MMM-ImagesPhotos) |roramirez |Show images and photos. |
|[MMM-Inspirobot](https://github.com/JonathanAndersonPE/MMM-inspirobot) |JonathanAndersonPE-GitHub |Displays AI generated inspirational images from Inspirobot.me. |
|[MMM-Instagram](https://github.com/kapsolas/MMM-Instagram) |kapsolas |Load the images from a users Instagram feed. The images are displayed on the mirror and animated. API key required. |
|[MMM-Instagram2020](https://github.com/AlexanderSalter/MMM-Instagram2020) |[AlexanderSalter](https://github.com/AlexanderSalter) |Display your Instagram photos and comments. It makes use of the new Facebook Instagram Graph API. |
|[MMM-InstagramView](https://gitlab.com/doctorfree/MMM-InstagramView) |[doctorfree](https://github.com/doctorfree) |Display your Instagram photos, videos, multiple media postings, and post description. Makes use of the Facebook Instagram Graph API. |
|[MMM-JEOPARDY-Enhanced](https://github.com/fering3/MMM-JEOPARDY-Enhanced) |fering3 |Discover a treasure trove of over 156,800 meticulously crafted clues and answers from the show, ensuring endless entertainment and excitement. |
|[MMM-JewishDate](https://github.com/yohaybn/MMM-JewishDate) |yohaybn |This module displays the current Jewish date. |
|[MMM-jokes](https://github.com/aegis1980/MMM-jokes) |aegis1980 |Load random jokes from the web. |
|[MMM-Kanji-Random](https://github.com/njwilliams/MMM-Kanji-Random) | njwilliams|Show a random Kanji. |
|[MMM-KudaGo](https://github.com/polarbearjngl/MMM-KudaGo) |polarbearjngl |Can show upcoming events (concerts, theater plays, exhibitions and etc.), that collected from [KudaGo](https://kudago.com). |
|[MMM-kudos](https://github.com/thomo/MMM-kudos) |thomo |Compliment clone - allows to define when (at which hour) the used kudo(compliment) subset will change and you can define further subsets - up to one for each hour. |
|[MMM-Launch](https://github.com/mykle1/MMM-Launch) |Mykle1 |Ever wonder just how often mankind is launching things into space? Once a year? Twice? WRONG! On a daily basis. Often, several times a day! Don’t believe it? Neither did I. |
|[MMM-Lastfm](https://github.com/RineshRamadhin/MMM-Lastfm) |[RineshRamadhin](https://github.com/RineshRamadhin) |Displays the Last.fm scrobble currently playing. Supports Spotify, YouTube, Tidal, SoundCloud, MixCloud and [many others](https://www.last.fm/about/trackmymusic). |
|[MMM-learnlanguage](https://github.com/thekampany/MMM-learnlanguage) |theKampany |Learn a (new foreign language) word every time you look in the mirror. |
|[MMM-Letterboxd](https://github.com/tristanburke/MMM-Letterboxd) |tristanburke |Display recent Letterbox reviews from a list of users. |
|[MMM-LibrespotJava](https://github.com/l3d00m/MMM-LibrespotJava) |l3d00m |Display the song you are currently streaming on your [Librespot Java](https://github.com/librespot-org/librespot-java) Spotify Speaker. |
|[MMM-LocalEvents](https://github.com/dwoolridge/MMM-LocalEvents) |dwoolridge |Upcoming events in your city from G**gle. Could be an update to the "Eventful API". Modular so additional event providers can be added. |
|[MMM-lichess-daily](https://github.com/tonymorris/MMM-lichess-daily) |tonymorris |The lichess.org daily puzzle. |
|[MMM-Lottery](https://github.com/mykle1/MMM-Lottery) |Mykle1 |Display truly random lottery numbers, coinciding with many International lotteries. |
|[MMM-LunarDate](https://github.com/MMRIZE/MMM-LunarDate) |MMRIZE |Displays the lunar date of today (Chinese Zodiac). |
|[MMM-MagicSuperHero](https://github.com/Lavve/MMM-MagicSuperHero) |Lavve |Shows super heroes on your mirror. |
|[MMM-MARS](https://github.com/mykle1/MMM-MARS) |Mykle1 |Mars Exploration Rover missions. |
|[MMM-MD](https://github.com/AndreaGrandieri/MMM-MD) |[AndreaGrandieri](https://github.com/AndreaGrandieri) |Write Markdown. Render it on the MagicMirror². |
|[MMM-Mensamuc](https://github.com/wiesty/MMM-Mensamuc) |wiesty |Module to display daily menu 🍔🥕 information from the canteens of the Studierendenwerk München Oberbayern as well as some other canteens. |
|[MMM-Minigjenbruksstasjon](https://github.com/blixhavn/MMM-Minigjenbruksstasjon) |Blixhavn |Show opening hours for mobile recycling stations in Oslo, Norway. API free, so if it looks intresting, check to see if you can use it for your city too! |
|[MMM-Mopidy-MPD](https://github.com/coderpussy/MMM-Mopidy-MPD) |c0d3rpu55y |Same like MMM-MPD but restyled and additional with volume level and played time. |
|[MMM-MP3Player](https://github.com/asimhsidd/MMM-MP3Player) |Asimsidd |Play music from USB pen drive as soon as it is inserted. |
|[MMM-MP3Player](https://github.com/x3mEr/MMM-MP3Player) |x3mEr |Play music from folder. It's a remade asimhsidd's MMM-MP3Player module. |
|[MMM-MPD](https://github.com/timjong93/MMM-MPD) |timjong93 |Uses MPD to show the state and playlist of your music player. |
|[MMM-Meniny](https://github.com/eouia/MMM-Meniny) |eouia |Display Slovak name of day. |
|[MMM-MinecraftStatus](https://github.com/ralberth/MMM-MinecraftStatus) |ralberth |Player status of Minecraft server. |
|[MMM-MotionControl](https://github.com/nischi/MMM-MotionControl) |Nischi |Control HDMI TV if some movement are detected from 3rd Party modules. |
|[MMM-MovieInfo](https://github.com/fewieden/MMM-MovieInfo) |fewieden |Display information about upcoming movies (title, cover, genre, rating, plot) or discover movies with custom filters. |
|[MMM-MovieListings](https://github.com/Tueti/MMM-MovieListings) |Tueti|Displays the currently airing top movies in theaters around you. |
|[MMM-MplayerRadio](https://github.com/Tom-Hirschberger/MMM-MplayerRadio) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Play m3u radio streams. Controllable by touch and notification. |
|[MMM-MPRIS2-WebSocket](https://github.com/buxxi/MMM-MPRIS2-WebSocket) |buxxi |Displays current playing media on a remote machine with a MPRIS2 capable player. |
|[MMM-MusicButler](https://github.com/jrettsch/MMM-MusicButler) |jrettsch |Displays new music releases from tracked artists on musicbutler.io. |
|[MMM-MyMinecraft](https://github.com/framboise-pi/MMM-MyMinecraft) |[framboise-pi](https://github.com/framboise-pi) |Displays Minecraft server(s) informations. |
|[MMM-MyTraktSeries](https://github.com/TheVieiraAkA/MMM-MyTraktSeries) |TheVieiraAkA |Display your show's watch progress in a private list in your [trakt.tv](https://trakt.tv) account. |
|[MMM-MyVideoPlayer](https://github.com/justjim1220/MMM-MyVideoPlayer) |justjim1220|A video player with buttons to select a video to play. |
|[MMM-NASA](https://github.com/mykle1/MMM-NASA) |Mykle1 |Stunning imagery and information about your universe. Choose from a host of categories. Looks amazing on your mirror! |
|[MMM-NameDay](https://github.com/RichieCZ/MMM-NameDay) |RichieCZ |Nameday module (multiple countries). |
|[MMM-Namnsdag](https://github.com/Menturan/MMM-Namnsdag) |[Menturan](https://github.com/Menturan) |Displays Swedish name of the day. |
|[MMM-nasaastropic](https://github.com/nebulx29/MMM-nasaastropic) |nebulx29 |Display NASA's astronomy picture of the day. |
|[MMM-NatureCalendar](https://github.com/mykle1/MMM-NatureCalendar) |Mykle1|Simple calendar. Optional Rotating Nature Scenes. Optional color schemes. 17 different languages. |
|[MMM-NEO](https://github.com/mykle1/MMM-NEO) |Mykle1 |Near Earth Objects passing by our planet this week. Be afraid. Be VERY afraid! |
|[MMM-next-episode](https://github.com/PierreGode/MMM-next-episode) |[Pierre Gode](https://github.com/PierreGode) |Display your upcomming show's and movies from your next-episode account. |
|[MMM-Nixie-Clock](https://github.com/nikobix/MMM-Nixie-Clock) |Nikobix| Simple virtual Nixie Clock. |
|[MMM-nixie-clock](https://github.com/Isaac-the-Man/MMM-nixie-clock) |[Isaac-the-Man](https://github.com/Isaac-the-Man) |Retro nixie clock display. |
|[MMM-NowPlayingOnAIMP](https://github.com/jesmak/MMM-NowPlayingOnAIMP) |[jesmak](https://github.com/jesmak) |Display the song you are currently listening to on AIMP. |
|[MMM-SpotifyReleases](https://github.com/Ruud14/MMM-SpotifyReleases) |[Ruud14](https://github.com/Ruud14) | Displays the latest releases from your favorite spotify artists. |
|[MMM-NowPlayingOnSpotify](https://github.com/raywo/MMM-NowPlayingOnSpotify) |raywo |Display the song you are currently listening to on Spotify. |
|[MMM-OClock](https://github.com/eouia/MMM-OClock) |eouia |O-clock inspired by PolarClock Screensaver. |
|[MMM-OnlineImagesViewer](https://github.com/NicholasRasi/MMM-OnlineImagesViewer) | [NicholasRasi](https://github.com/NicholasRasi) |Displays images from online URLs, useful for showing images from webcams. |
|[on-this-day](https://github.com/elliefairholm/on-this-day) |elliefairholm|Make mirrors great again (?): a daily historical fact. |
|[MMM-Overwatch](https://github.com/retroflex/MMM-Overwatch) |retroflex|Shows stats for Overwatch players. |
|[MMM-PandorasMirror](https://github.com/spelinski/MMM-PandorasMirror) |spelinski |A module for streaming Pandora music. |
|[MMM-PaprikaMenu](https://github.com/kaelspencer/MMM-PaprikaMenu) |[kaelspencer](https://github.com/kaelspencer) |Displays a weekly meal menu from the Paprika Recipe Manager app. |
|[MMM-PenPlotter](https://github.com/jbamford/MMM-PenPlotter) |[jbamford](https://github.com/jbamford) |Render mesmerizing line animations on your mirror. |
|[MMM-PetFinder](https://github.com/PhantomOffKanagawa/MMM-PetFinder) |PhantomOffKanagawa |All types of pets for adoption. Cat, dog, bird, horse, rabbit, reptile, smallfurry, barnyard. |
|[MMM-piwigo-photo-wheel](https://github.com/nsieg/MMM-piwigo-photo-wheel) |[nsieg](https://github.com/nsieg) |Display photos downloaded from a [Piwigo](https://piwigo.org) photo library instance. |
|[MMM-PlexNowPlaying](https://github.com/glitch452/MMM-PlexNowPlaying) |glitch452 |Displays the list of playback sessions for a Plex Media Server. |
|[MMM-PL_WOTD](https://github.com/mjb527/MMM-PL_WOTD) |mjb527 |Displays a Polish Word of the Day with examples and the English translations. |
|[MMM-Podcast2](https://github.com/Ax-LED/MMM-Podcast2) |Ax-LED |This module can stream the video of 100 Sekunden Tagesschau by using omxplayer. It can be controlled by MM notification system. |
|[MMM-Podcast](https://github.com/ptrbld/MMM-Podcast) |PtrBld |This module can show/hide a video downloaded from a Podcast or a private server (needs static file path). At the moment you can only display the video by clicking a button (use the MMM-Button module). |
|[MMM-PoemOfTheDay](https://github.com/Steven-Gassert/MMM-PoemOfTheDay) |Steven Gassert|Display a poem of the day, in the language(s) of your choice. |
|[MMM-PopulationClock](https://github.com/mykle1/MMM-PopulationClock) |Mykle1 |Live World Population Clock. |
|[MMM-PokemonGOEvents](https://github.com/bigfoott/MMM-PokemonGOEvents) |[bigfoott](https://github.com/bigfoott) |Displays current or upcoming Pokemon GO Events. Event data is scraped from [LeekDuck](https://www.leekduck.com/events). |
|[MMM-profile](https://github.com/kurtern84/MMM-profile) |[Kurtern84](https://github.com/kurtern84) |A simple module to show a profilpicture with your name and wheater report for your MagicMirrorDisplays Swedish name of the day. |
|[MMM-Pure-Snow](https://github.com/ptornhult/MMM-Pure-Snow) |ptornhult |Another snow plugin to improve your winter experience. |
|[MMM-RandomPhoto](https://github.com/skuethe/MMM-RandomPhoto) |skuethe |Load a random photo from picsum. Originally by diego-vieira, now with support for local paths and NextCloud shares. |
|[MMM-RandomYouTubePlayer](https://github.com/justjim1220/MMM-RandomYouTubePlayer) |justjim1220 |Load a playlist into a YouTube player, AND shuffle the videos in the playlist. |
|[MMM-rbtv-sendeplan](https://github.com/juliankern/MMM-rbtv-sendeplan) | [juliankern](https://github.com/juliankern) |Displays the live timetable of the German pop culture TV/Streaming channel RocketBeansTV. |
|[MMM-Recipe](https://github.com/cowboysdude/MMM-Recipe) |Cowboysdude |Displays a new recipe everyday. |
|[MMM-Reddit](https://github.com/kjb085/MMM-Reddit) |kjb085 |Displays top level content from Reddit in either headlines or image based display types. |
|[MMM-Reddito](https://github.com/bittiez/MMM-Reddito) |bittiez |Shows specified subreddits(Text only), can have multiple instances. |
|[MMM-RedditKarma](https://github.com/rcberg3/MMM-RedditKarma) |rcberg3 |A simple module to display user karma from Reddit.com. |
|[MMM-Rijks](https://github.com/73cirdan/MMM-Rijks) |73cirdan |Module for Rijks Museum. This was developed using the Rijksmuseum API. |
|[MMM-RottenTomatoes](https://github.com/AdamMoses-GitHub/MMM-RottenTomatoes) |AdamMoses-GitHub |Displays the Rotten Tomatoes meter score for the current box office and movies coming soon. |
|[MMM-RocketLeagueZ](https://github.com/Zeprakadebra/MMM-RocketLeagueZ) |Zeprakadebra |Displays Rocket League Stats. |
|[MMM-SearchLight](https://github.com/mykle1/MMM-SearchLight) |Mykle1 |Screensaver. |
|[MMM-Screencast](https://github.com/kevinatown/MMM-Screencast) |kevinatown |Cast a video from your phone to your mirror (currently can only cast YouTube). |
|[MMM-ScriptScheduler](https://github.com/ralberth/MMM-ScriptScheduler) |ralberth |Run a set of command-line scripts on a cron schedule and display an icon to differentiate. |
|[MMM-Scrobbler](https://github.com/PtrBld/MMM-Scrobbler) |PtrBld |Display the current playing song from Spotify, ITunes and Co. |
|[MMM-SimpleText](https://github.com/SaltyRiver/MMM-SimpleText) |SaltyRiver|Simple and plain text module with some minor formatting options. Can also display content from text files with multiple lines. |
|[MMM-slamfm-playing-now](https://github.com/ngnijland/MMM-slamfm-playing-now) |[ngnijland](https://github.com/ngnijland) |Show what's currently playing now on the dutch radio station Slam!. |
|[MMM-Snow](https://github.com/MichMich/MMM-Snow) |MichMich |More realistic snow plugin to improve your winter experience. |
|[MMM-SolarPicture](https://github.com/grenagit/MMM-SolarPicture) |Grena |Display the last Solar Dynamics Observatory (SDO) picture. |
|[MMM-SORT](https://github.com/mykle1/MMM-SORT) |Mykle1 |Static Or Rotating Tides module. Replaces/combines MMM-SimpleTides and MMM-StaticTides. |
|[MMM-Space](https://github.com/grabenhenrich/MMM-Space) |grabenhenrich |Adds vertical space (as HTML div) between modules. |
|[MMM-SpotifyConnectUI](https://github.com/CatoAntonsen/MMM-SpotifyConnectUI) |CatoAntonsen |Display information from Spotify Connect e.g. cover, artist and track information. |
|[MMM-Spotify](https://github.com/skuethe/MMM-Spotify) |skuethe |Spotify Controller - with device and account switch buttons, easy volume change via touch and much more. |
|[MMM-SpotifyHelper](https://github.com/victor-paumier/MMM-SpotifyHelper) |victor-paumier |Add events to MMM-Spotify to manage volume and playlists. |
|[MMM-SteamPlaytime](https://github.com/buxxi/MMM-SteamPlaytime) | buxxi |Displays time spent on games on Steam for a specific user. |
|[MMM-stoic-quotes](https://github.com/pal-thomassen/MMM-stoic-quotes) | pal-thomassen | Display a stoic quote at a given interval or time of day. |
|[MMM-SunRiseSet](https://github.com/mykle1/MMM-SunRiseSet) |Mykle1 |More information than you ever wanted to know about the rising and setting of the sun. |
|[MMM-TautulliActivity](https://github.com/derekn/MMM-TautulliActivity) |derekn |Displays the currently playing Plex stream activity from [Tautulli](https://tautulli.com). |
|[MMM-text-clock](https://github.com/ngnijland/MMM-text-clock) |[ngnijland](https://github.com/ngnijland) |A clock which shows the time as text. |
|[MMM-TextPerWeek](https://github.com/retroflex/MMM-TextPerWeek) |retroflex|Shows a different text each week. |
|[MMM-TimeTreeEvent](https://github.com/sabo10o29/MMM-TimeTreeEvent) |sabo10o29|Shows your TimeTree event. |
|[MMM-tns](https://github.com/JulienPeloton/MMM-tns) |[JulienPeloton](https://github.com/JulienPeloton) |Module to display latest new astronomical transients from [TNS](https://wis-tns.weizmann.ac.il) such as [supernova](https://en.wikipedia.org/wiki/Supernova) candidates. |
|[MMM-Trakt](https://github.com/Kiina/MMM-trakt) |Kiina |Display your upcoming Shows from your [trakt.tv](https://trakt.tv) account. |
|[MMM-TvheadendDVR](https://github.com/XBCreepinJesus/MMM-TvheadendDVR) |[CreepinJesus](https://github.com/XBCreepinJesus) |Show your upcoming Tvheadend recordings. |
|[MMM-TweetsByTimelineOrList](https://github.com/AdamMoses-GitHub/MMM-TweetsByTimelineOrList) |AdamMoses-GitHub |Displays tweets a few at a time from a user's home timeline or list. |
|[MMM-TwitchAlert](https://github.com/WilliamFitzjohn/MMM-TwitchAlert) |[WilliamFitzjohn](https://github.com/WilliamFitzjohn) |Get notified when your favourite Twitch streamers go live. |
|[MMM-TwitterTrendsByPlace](https://github.com/AdamMoses-GitHub/MMM-TwitterTrendsByPlace) |AdamMoses-GitHub |Displays the Twitter Trending Topics for a given place or city, as well as showing the tweet volume for each topic. |
|[MMM-social-counter](https://github.com/ngnijland/MMM-social-counter) |[ngnijland](https://github.com/ngnijland) |Displays the follower count of a Twitter user of choice. |
|[MMM-Udvaronc](https://github.com/balassy/MMM-Udvaronc) |[balassy](https://github.com/balassy) |Displays Hungarian compliments from [Uvaronc](https://udvaronc.hu). |
|[MMM-Unsplash](https://github.com/parnic/MMM-Unsplash) |Parnic|Display a random image from Unsplash categories. |
|[MMM-VideoPlayer](https://github.com/asimhsidd/MMM-VideoPlayer) |Asimsidd |A module for playing video from any device on the same network. |
|[MMM-Videoplayer](https://github.com/Snille/MMM-Videoplayer) |[Snille](https://github.com/Snille) |Play a video file (from local folder or internet) in any region. The module will pause the video when hidden and resume when shown. You can also pause and play by using notifications. |
|[MMM-VocabularyTrainer](https://github.com/fewieden/MMM-VocabularyTrainer) |[fewieden](https://github.com/fewieden) |Learn new languages on your MagicMirror². |
|[MMM-Volume](https://github.com/Anonym-tsk/MMM-Volume) |Anonym-tsk |Control volume of MagicMirror². |
|[MMM-Wallpaper](https://github.com/kolbyjack/MMM-Wallpaper) |kolbyjack |Rotates through wallpapers from Bing or Reddit. |
|[MMM-Wallpaper](https://github.com/jupadin/MMM-Wallpaper) |[jupadin](https://github.com/jupadin) |Display images from Unsplash as wallpapers. |
|[MMM-WordOfTheDay](https://github.com/jmwyds/MMM-WordOfTheDay) |jmwyds |Displays the Merriam-Webster word of the day along with its part of speech, pronunciation, definition, and an example. |
|[MMM-YouTube-API](https://github.com/C4TFLY/MMM-YouTube-API) |C4TFLY |Enables easy integration of YouTube videos. |
|[MMM-YT-SubCount](https://github.com/choffmann/MMM-YT-SubCount) |[choffmann](https://github.com/choffmann) |Show the subscription from Youtube Channel. |
|[MMM-YouTube-Live-Stream](https://github.com/ngnijland/MMM-YouTube-Live-Stream) |[ngnijland](https://github.com/ngnijland) |A module that checks if a YouTube channel if streaming. If it is, it plays the live stream. |
|[MMM-mumble](https://github.com/ThePirateWhoSmellsOfSunflowers/MMM-mumble) |TPWSOS |Display users currently connected on the mumble server (murmur). |
|[MMM-quote-of-the-day](https://github.com/Sispheor/MMM-quote-of-the-day) | Sispheor|Show a random quote from an online collection of quotations by authors, celebrities, and newsmakers. Multi language supported. |
|[MMM-Quotable](https://github.com/dfanica/MMM-Quotable) | dfanica|Display random quotes using the [Quotable API](https://github.com/lukePeavey/quotable). Filters quotes by max length and tags. |
|[MMM-teamspeak3](https://github.com/Thlb/MMM-teamspeak3) |Thlb |Display client list of a Teamspeak3 server. |
|[MMM-volumio-playing](https://github.com/mrdis/MMM-volumio-playing) |mrdis |Displays what a Volumio device is currently playing. |
|[PlutoTime](https://github.com/croxis/PlutoTime) |croxis |Display the next time on a clear morning or evening that you can go outside and experience the brightness of high noon on Pluto. |
|[MMM-bernwordclock](https://github.com/splattner/MMM-bernwordclock) |splattner |Displays a Word Clock written in the Swiss German dialect of Bern. |
|[MagicMirror-QuoteCatalog](https://github.com/salpar/MagicMirror-QuoteCatalog) |salpar |Displays a random quote from various movies, books, and people. |
|[WallberryTheme](https://github.com/delightedCrow/WallberryTheme) |delightedCrow|Re-themes MagicMirror² to look like a beautiful digital photo wall display. It adds a new font, styles, redesigned clock and weather displays, and rotating background image pulled from unsplash.com. |
|[planetrise](https://github.com/croxis/planetrise) |croxis |Display the rise and set times of the planets. |
|[random_quotes](https://github.com/KirAsh4/random_quotes) |KirAsh4 |Display random quotes from brainyquote. |
|[MMM-RandomQuotes](https://github.com/Jacopo1891/MMM-RandomQuotes) |[Jacopo1891](https://github.com/jacopo1891) |Display a random quote from various authorship using Paperquote's API. |
|[twitControl](https://github.com/Blastitt/twitControl) |Blastitt |Display your Twitter feed. |
|[worldclock](https://github.com/ulrichwisser/worldclock) |ulrichwisser |Display local time of several locations. |
|[MMM-FunnyHolidays](https://github.com/mattileh/MMM-FunnyHolidays) |Mattileh|Shows Today's and Tomorrow's "funny" holidays around world (datasource <www.webcal.fi>). |
|[MMM-yijv](https://github.com/jdonge/MMM-yijv) |jdonge|Instead of default compliments with classical poems, just supports Chinese.随机产生一句古诗词。. |
|[MMM-XKCD](https://github.com/jupadin/MMM-XKCD) |[jupadin](https://github.com/jupadin) |Displays either the daily XKCD comic or a random XKCD comic. |

### Health

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-Breathwork](https://github.com/yashatgit/MMM-Breathwork) |Yash | Quick Breathing Exercise to calm you down. |
|[MMM-COVID19](https://github.com/bibaldo/MMM-COVID19) |bibaldo| Keep track of Corona Virus (COVID-19) cases via rapidapi API. |
|[MMM-COVID19-AMPEL](https://github.com/magic21nrw/MMM-COVID19-AMPEL) |magic21nrw | German Ampel for Incidence Value for your City. |
|[MMM-covid19](https://github.com/0m4r/MMM-covid19) |0m4r | Live covid19 numbers provided via <https://covid19api.com/>. |
|[MMM-GoogleFit](https://github.com/fry0815/MMM-GoogleFit) |fry0815 |Display google fit daily step count and weights. |
|[MMM-JustForTodayMeditation](https://github.com/LeftBrainCreated/MMM-JustForTodayMeditation) |LeftBrainCreated |Displays today's NA "Just For Today" Header. |
|[MMM-Nightscout](https://github.com/bureus/MMM-Nightscout) |bureus | Keep track of blood glucose levels with ease thru your MagicMirror². |
|[MMM-OneTouchReveal](https://github.com/Canonip/MMM-OneTouchReveal) |Canonip | Keep track of blood glucose levels measured with your LifeScan OneTouch Glucose Meter. |
|[MMM-Oura](https://github.com/erchenger/MMM-Oura) |[erchenger](https://github.com/erchenger) | Allows you to see last night's sleep data from your Oura sleep tracker. WIP. |
|[MMM-Oura2](https://github.com/themox/MMM-Oura2) |[themox](https://github.com/themox) | A more detailed Oura data display including readiness scores and heart rate data. |
|[MMM-Pregnancy](https://github.com/bibaldo/MMM-Pregnancy) |bibaldo | Allows you to get instant info of your developing pregnancy. |
|[MMM-SugarValue](https://github.com/balharrie/MMM-SugarValue) |balharrie | Displays last reading from your Dexcom G6 via the share API. |
|[MMM-WaterReminder](https://github.com/thiagomides/MMM-WaterReminder) |thiagomides | A simple Water Reminder Module. |

### Education

|Title|Maintainer|Description|
|:-|:-:|:-|
|[MMM-Bengali](https://github.com/ethanwang4/MMM-Bengali) | ethanwang4 |Cyclically displays Bengali Words and Bengali Pronunciations with English Translations. |
|[MMM-BirdNET](https://github.com/BrianHepler/MMM-BirdNET) | [Brian Hepler](https://github.com/BrianHepler) | Display submissions to BirdNET, Cornell University's machine learning project to identify birds by their song. |
|[MMM-Canvas](https://github.com/chase-cromwell/MMM-Canvas) |[Chase Cromwell](https://github.com/chase-cromwell) |Module to display upcoming assignments from Canvas LMS platform. |
|[MMM-eswordoftheday](https://github.com/daniel-windsor/MMM-eswordoftheday) |[Dan Windsor](https://github.com/daniel-windsor) |Display a Spanish word of the day along with translations and example sentences. |
|[facts](https://github.com/alanshen111/facts) |[Alan Shen](https://github.com/alanshen111) |Displays some ✨interesting✨ facts! Makes your mirror look like an RPG loading screen. Example screenshot included. |
|[MMM-FF-cht-sh](https://github.com/shin10/MMM-FF-cht-sh) | shin10 |Display random or your most treasured [cheat sheets](https://cht.sh) and learn something new while you have your cup of coffee. |
|[MMM-Hanzi](https://github.com/tderflinger/MMM-Hanzi) | TD |Learn Chinese Hanzi characters directly on your MagicMirror². This module rotates between a configurable number of characters. |
|[MMM-Planetarium](https://github.com/MMRIZE/MMM-Planetarium) |MMRIZE |Make your mirror to a Planetarium. |
|[MMM-Skola24](https://github.com/retroflex/MMM-Skola24) |retroflex|Shows this week's school timetable from the Swedish school system Skola24. |
|[MMM-Webuntis](https://github.com/thyed/MMM-Webuntis) | thyed |It allows you to display your kids' canceled and irregular lessons for schools using [Untis](https://www.untis.at) software to organize school's timetables. |
|[MMM-WordGenius](https://github.com/drventure/MMM-WordGenius) |drventure |Displays the WordGenius.com word of the day along with its part of speech, pronunciation, definition, and occasionally, its origin. |

### Outdated Modules

List of modules that are abandoned, deprecated, not working, or that are obsolete.
|Title|Maintainer|Description|State|
|:-|:-:|:-|:-|
|[MMM-BMW-CC](https://github.com/mykle1/MMM-BMW-CC) |Mykle1 |Weather designed for bottom bar position, now using the ClimaCell API. | Abandoned. The API endpoint changed. This module needs updated, but the author is inactive. |
|[MMM-Census](https://github.com/mykle1/MMM-Census) |Mykle1 |World Population and demographics, by age and sex, or by individual country. 1950 - 2100. | Abandoned. The API endpoint changed. There is a PR to fix that, but the author is inactive. |
|[MMM-Covid19-Vaccination](https://github.com/fhinder/MMM-Covid19-Vaccination) |fhinder |Keep track of the covid19 vaccination progress for Germany/German states. | Obsolete, no new data since 2022-04-27. |
|[MMM-covid19uk-stats](https://github.com/blighter/MMM-covid19uk-stats) |[blighter](https://github.com/blighter) | This module displays a table of the 5 latest statistics for COVID-19 New Vaccinations as published by the UK Government. | Obsolete, no new data since 2022-05-20. |
|[MMM-Earthquake](https://github.com/mykle1/MMM-Earthquake) |Mykle1 |The probability of an earthquake in your city. You'll be surprised! | Deprecated. API is disabled. |
|[MMM-Events](https://github.com/mykle1/MMM-Events) |Mykle1 |Upcoming events in your city. Concerts, Performances, Comedy Shows, Sporting Events, Theatre, Exhibits, Art Galleries, Museums, Festivals, Food & Drink and many more. | Deprecated. Eventful API discontinued. This module needs updated. |
|[mmm-food2fork-recipes](https://github.com/spectroman/mmm-food2fork-recipes) |Spectroman |Fetches one recipe type per day from food2fork API and display as a small menu. | Deprecated. food2fork API isn't reachable anymore. |
|[iFrame](https://github.com/desertblade/iFrame) |desertblade |A simple way to add an iFrame of any web content. | Abandoned. Repo has been archived at 2019-03-08. |
|[MMM-json-feed](https://github.com/amcolash/MMM-json-feed) |amcolash |Display data from any JSON source. | Deprecated. Repo has been archived at 2020-08-03. |
|[MMM-BMW-DS](https://github.com/mykle1/MMM-BMW-DS) |Mykle1 |Weather designed for bottom bar position. | Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-DarkSky24Hours](https://github.com/thobach/MMM-DarkSky24Hours) |thobach |Shows weather information for the next 24 hours using the Dark Sky API. The idea of this module is to give you confidence on what to wear when you go outside / to work, or what transport mode you should take (in case you are a good weather-only biker). The hourly forecast gives you a good decision basis based on the weather condition at the times you go to work and return home. | Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-darksky-hourly](https://github.com/jacquesCedric/MMM-darksky-hourly) |JacquesCedric |Hourly weather and precipitation pulled from DarkSky. | Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-DarkSkyRadar](https://github.com/vincep5/MMM-DarkSkyRadar) |vincep5 |Display a radar map from DarkSky. | Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-DarkSkyForecast](https://github.com/jclarke0000/MMM-DarkSkyForecast) |jclarke0000 |A weather module that displays current, hourly and daily forecast information using data from the Dark Sky API. | Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-Discogs](https://github.com/mboskamp/MMM-Discogs) |mboskamp |Display a random release from your [discogs.com](https://www.discogs.com) music collection. | Abandoned. Repo has been archived at 2022-08-26. |
|[MMM-DropboxWallpaper](https://github.com/Mong-ni/MMM-DropboxWallpaper) |Mong-ni |Show photos from `Dropbox` as wallpaper. | Successor is MMM-DropboxPictures. |
|[MMM-EARTH-Live](https://github.com/mykle1/MMM-EARTH-Live) |Mykle1 |Live video of the Earth from the International Space Station. | Abandoned. The URL to fetch the video doesn't work anymore. The author is inactive. |
|[MMM-GPSWeather](https://github.com/mochman/MMM-GPSWeather) |mochman |Display weather from a self-updated GPS Location. | Abandoned. Repo has been archived at 2022-02-27. |
|[MMM-LICE](https://github.com/mykle1/MMM-LICE) |Mykle1 |Live International Currency Exchange. | Abandoned. No reactions to issues since years. Missing instructions to install 'request'. |
|[MMM-Lunartic](https://github.com/mykle1/MMM-Lunartic) |Mykle1 |Up to the minute information about our Lunar partner, with a splash of EyeCandy, to boot! | Deprecated. Doesn't work anymore (API is down). |
|[mm-music-player](https://github.com/masters1222/mm-music-player) |masters1222 |Simple player to play your music. | Abandoned. No reactions to issues since years. No installation instructions. It no longer seems to work. |
|[MMM-NJTransit](https://github.com/dimitrystd/MMM-NJTransit) |Dmitry Studynskyi |Real-time bus tracking for NJ Transit. | Deprecated. Old API doesn't work anymore. There is a new API, but it's not clear if keys are available. 2023-12-01. |
|[MagicMirror-Olympia-Module](https://github.com/GHLasse/MagicMirror-Olympia-Module) |ghlasse |Display the medals for the summer olympics 2016. | Outdated: Only works for Rio 2016 Summer Olympics. |
|[motiondetector](https://github.com/alexyak/motiondetector) |alexyak |Camera based motion detector. | Abandoned. No reactions to issues since years. No installation instructions. |
|[MMM-OneTracker](https://github.com/seeshaughnessy/MMM-OneTracker) |seeshaughnessy |Use OneTracker app to deliveries/packages by forwarding from any email address. | Deprecated. Module doesn't work without workaround (`npm install node-fetch@2`) and author doesn't work on it anymore. Maybe he would react to a PR. Status as of 2023-12-03. |
|[MMM-PLOW](https://github.com/mykle1/MMM-PLOW) |Mykle1 |Pig Latin On Weather! Multiple views in a single module. Driven by Darksky API. | Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-Pull](https://github.com/mboskamp/MMM-Pull) |mboskamp |This module enables the user to pull updates for modules and/or MagicMirror² itself via Telegram commands. | Abandoned. Repo has been archived at 2022-08-26. |
|[MMM-PIR](https://github.com/mboskamp/MMM-PIR) |mboskamp |Another PIR monitoring module that allows you to run custom scripts and integrates MMM-TelegramBot commands. | Abandoned. Repo has been archived at 2022-08-26. |
|[MMM-RKI-Covid19](https://github.com/fhinder/MMM-RKI-Covid19) |fhinder| RKI-Covid19 data for German counties. | Obsolete, no new data. |
|[MMM-Ruter](https://github.com/CatoAntonsen/MMM-Ruter) |CatoAntonsen |Display public transport information for Oslo and Akershus in Norway. | Abandoned. Repo has been archived at 2019-03-14. See [MMM-Entur-tavle](https://github.com/Arve/MMM-Entur-tavle) instead. |
|[MMM-Scenes](https://github.com/MMRIZE/MMM-Scenes) |MMRIZE |Module to change screen scenes by time and order with ANIMATION EFFECT. |Deprecated. The successor is MMM-Scenes2. |
|[MMM-SFMuniBusTimes](https://github.com/vikramraja1995/MMM-SFMuniBusTimes) |[vikramraja1995](https://github.com/vikramraja1995) | Displays the ETA of San Francisco's MUNI Bus and Rail systems based on the given stops and routes. | Abandoned. The API used no longer works, there is a new API but the developer no longer seems to be active. |
|[MMM-WeatherOrNot](https://github.com/mykle1/MMM-WeatherOrNot) |Mykle1 |Squeeze or stretch it. Watch it respond by reformatting itself. Fully customizable. Also driven by Darksky API. | Deprecated. DarkSky API no longer works since 2023-03-31. |
|[wuforecast](https://github.com/MattLugar/wuforecast) |MattLugar |Weather Underground Forecast Module Retrieves forecast from Weather Underground. Also adds a percentage probability of precipitation to forecast display. | Deprecated. Wunderground API isn't working anymore. |
|[MMM-WunderGround](https://github.com/RedNax67/MMM-WunderGround) |RedNax67 |Display weather based on wunderground API. | Deprecated. Wunderground API isn't working anymore. Check out MMM-MyWeather which is a fork with another API. |
|[MMM-wundergroundBar](https://github.com/Fifteen15Studios/MMM-wundergroundBar) |Fifteen15Studios |Minimalist Weather for the bottom_bar or thirds position of your mirror. | Deprecated. Wunderground API isn't working anymore. |