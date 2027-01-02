# Awesome Space

A curated list of space-related code, APIs, data, and other resources.

[Please contribute!](contributing.md)

## Table of Contents

<!-- Start TOC (do not remove me) -->
* [Astronomy](#astronomy)
  * [Astronomy APIs](#astronomy-apis)
  * [Astronomy Software](#astronomy-software)
    * [Radio Astronomy](#radio-astronomy)
    * [Visualization](#visualization)
  * [SDKs &amp; Software Development Tools](#sdks-amp-software-development-tools)
* [Community](#community)
  * [Learning Materials](#learning-materials)
  * [Space Hackathons and Challenges](#space-hackathons-and-challenges)
  * [Working Groups](#working-groups)
* [Data](#data)
  * [Analytics & Visualization](#analytics--visualization)
  * [Astronomy Data](#astronomy-data)
  * [Data Directories](#data-directories)
  * [Data Wrangling Tools](#data-wrangling-tools)
  * [Earth](#earth)
  * [Extrasolar Planets](#extrasolar-planets)
  * [Launches](#launches)
  * [Solar System Data](#solar-system-data)
    * [Orbits](#orbits)
  * [Space News](#space-news)
* [Spacecraft](#spacecraft)
  * [Full Satellites](#full-satellites)
  * [General Software](#general-software)
  * [Ground Stations](#ground-stations)
  * [Mission Control](#mission-control)
  * [Mission Design](#mission-design)
  * [Simulation](#simulation)
  * [Spacecraft Hardware](#spacecraft-hardware)
    * [GNSS Receivers](#gnss-receivers)
    * [Radios](#radios)
    * [Star Trackers](#star-trackers)
  * [Spacecraft Software](#spacecraft-software)
    * [Legacy](#legacy)
  * [Tracking & Orbit Determination](#tracking--orbit-determination)
<!-- End TOC (do not remove me) -->


<!-- Start Links (do not remove me) -->

## Astronomy

### Astronomy APIs

* [AstroBin API](http://www.astrobin.com/help/api/) - AstroBin is an image hosting website specifically targeted to astrophotographers. Its API offers a basic set of RESTful endpoints. Currently the API is read-only, and  allows you to get data about images, and perform basic searches.
* [astrometry.net](http://astrometry.net/) - "If you have astronomical imaging of the sky with celestial coordinates you do not know—or do not trust—then Astrometry.net is for you. Input an image and we'll give you back astrometric calibration meta-data, plus lists of known objects falling inside the field of view."
* [CycleCalcs](https://www.cyclecalcs.com/api.html) - Free astronomy API for moon phase, sunrise and sunset, rise and set times, planet positions, eclipses and conjunctions from 1700 to 2200. No key needed on the free tier, and also available as an MCP server.
* [Markarian Multiwavelength Data Center (MMDC)](https://mmdc.am/) - Multiwavelength SEDs and light curves of blazars from archival catalogues and new Swift, NuSTAR and Fermi-LAT analyses, with a REST API, a Python client ([astro-mmdc](https://github.com/icranet/astro-mmdc)) and SSC/EIC/hadronic modeling.
* [Open Astronomy Catalog API](https://astrocats.space/) - The Open Astronomy Catalog API (OACAPI) offers a lightweight, simple way to access data available via the Open Astronomy Catalogs (e.g. the Open Supernova, Tidal Disruption, Kilonova, and Fast Stars Catalogs).
* [SpaceXDB-Api](https://github.com/R4yGM/SpaceXDB-Api) - [SpaceXDB](https://www.spacexdb.cf) is a website containing SpaceX launch information and telemetry.

### Astronomy Software

#### Radio Astronomy

* [VIRGO](https://github.com/0xCoto/VIRGO) - An open-source Spectrometer for Radio Astronomy

#### Visualization

* [100,000 Stars](https://stars.chromeexperiments.com/) - 100,000 Stars is an interactive visualization of the stellar neighborhood showing the location of 119,617 nearby stars.
* [ANISE](https://github.com/nyx-space/anise) - ANISE provides a toolkit and files for Attitude, Navigation, Instrument, Spacecraft, and Ephemeris data. It's a modern replacement of the NAIF SPICE toolkit.
* [ArabSkyPedia Interactive Sky Atlas](https://arabskypedia.com/atlas/) - Free Arabic-language sky atlas for phones and browsers: point the device at the sky to see star and planet names for your location, with a field-of-view frame for binoculars, telescopes and cameras.
* [Celestia](https://celestia.space/) - Free real-time 3D visualization of space. (See also [Celestia Motherlode](http://www.celestiamotherlode.net/) for many add-ons.)
* [Cesium.js](https://cesiumjs.org/) - An open-source JavaScript library for world-class 3D globes and maps
* [ChronosphereX](https://chronospherex.com/) - Browser viewer that lays NASA SPHEREx images of any spot on one grid with older 2MASS and WISE images of the same spot, to watch nearby stars and brown dwarfs move over up to 27 years and measure their motion.
* [Cosmic Timeline](https://cosmic-timeline.netlify.app/) - Interactive journey through the history of the universe, from the Planck epoch to today, with the physical values at each instant computed from the Planck 2018 cosmological model.
* [Gaia Sky](https://zah.uni-heidelberg.de/institutes/ari/gaia/outreach/gaiasky/) - Real-time, 3D, astronomy visualization software developed in the framework of ESA's Gaia mission. Runs on Windows, Linux and macOS.
* [Harmony of the Spheres](https://github.com/TheHappyKoala/Harmony-of-the-Spheres) - Newtonian gravity and space simulator that runs in your browser
* [KStars](https://edu.kde.org/kstars/) - KStars is free, open source, cross-platform astronomy software. It provides many features, including a graphical simulation of the night sky, observing planner, a sky calendar tool, an FOV editor, and more.
* [LeoLabs Visualization](https://platform.leolabs.space/visualization) - Low Earth Orbit Catalog Visualization.
* [Mars Now](https://mars.nasa.gov/explore/mars-now/) - This visualization shows the current location and communication activity of all operating landers, rovers and orbiters at Mars that transmit data to Earth via NASA’s Mars Relay Network.
* [NASA Eyes](https://eyes.nasa.gov/) - Immersible apps to explore the Earth and solar system
* [Orb Viewer](https://parsecsreach.com/orbviewer) - Visualization of all the asteroids in the MPC database.
* [Orbit Simulator](http://www.orbitsimulator.com/gravity/articles/what.html) - A powerful numerical integration tool. "By performing n-body simulations, you can study the orbits of planets, moons, asteroids, or any object in the universe."
* [Orbiter 2016](http://orbit.medphys.ucl.ac.uk/) - Open source spaceflight simulator with many addons for historical missions. [Installation Instructions.](https://www.reddit.com/r/Orbiter/comments/mx2mjz/guide_for_beginners_to_orbiter/)
* [Overhead](https://overheadexplorer.com/) - A browser-based real-time night sky map and interactive 3D rocket explorer (Saturn V, Artemis II, Falcon 9), part of a combined astronautics/aviation tracking site.
* [SkyLive](https://skylive.world/) - Live sky cams, aurora cams and launch webcasts, each with a map of the sky above the camera showing the Moon phase, the naked-eye planets and the brightest stars. Also has a calendar of sky events and a feed for sharing astrophotos. Free to watch without an account.
* [Solar Wanderer](https://sw.icodestar.net) - A 1:1 real-time, browser-based solar system explorer using NASA JPL ephemerides. Seamless landing from orbit to walking on the surface, ray-marched atmospheres, and coverage out to the Oort Cloud. ([source](https://github.com/hyqzz/Solar-Wanderer))
* [SpaceEngine](https://spaceengine.org) : Realistic universe simulator and planetarium. Old versions are [free](http://old.spaceengine.org/load/old_versions/4).
* [Stellarium](http://stellarium.org/) - Open source planetarium for your computer

### SDKs &amp; Software Development Tools

* [ASCL.net](http://ascl.net/) - A free online registry for source code of interest to astronomers and astrophysicists
* [AstroKit](https://github.com/typpo/astrokit) - A web-based toolset for performing lightcurve photometry
* [astrometry.net](http://astrometry.net/use.html) - Code and an API for generating astrometric calibration meta-data
* [AstroPy](https://www.astropy.org) - Collection of software packages written in Python and designed for use in astronomy
* [Rebound](https://github.com/hannorein/rebound) - A multi-purpose N-body integrator
* [Skyfield](https://rhodesmill.org/skyfield/) - Skyfield computes positions for the stars, planets, and satellites in orbit around the Earth.
* [Spacekit.js](https://typpo.github.io/spacekit/) - An open-source library for building interactive Javascript- and WebGL-based space visualizations.

## Community

### Learning Materials

* [Awesome Assured Autonomy](https://github.com/sylvesterkaczmarek/awesome-assured-autonomy) - Curated research, tools, benchmarks, standards, and open-source systems for assuring autonomous systems.
* [Awesome Space Autonomy](https://github.com/sylvesterkaczmarek/awesome-space-autonomy) - Curated research, flight demonstrations, software, tools, and guidance for autonomous spacecraft and space robots.
* [NewSpace Startup Legal Guide](https://www.buzko.legal/practices-eng/space#newspace-startup-legal-guide) – A guide tailored for space industry startups. It covers licensing of space activities, public-private partnerships in space, legal intricacies of launching payloads, space risk insurance, etc.
* [NITARP](https://nitarp.ipac.caltech.edu/page/other_epo_programs) - NITARP, the NASA/IPAC Teacher Archive Research Program, gets teachers & students involved in authentic astronomical research.
* [RDFvocab](https://github.com/chronos-pramantha/RDFvocab) - A collection of linked data ontologies (semantically linked representations) that describe astronomical and space engineering concepts. Can be used to link popular data sets like [DBPedia](https://wiki.dbpedia.org).
* [Resources and references on the topic of space exploration](https://space.meta.stackexchange.com/questions/249/resources-and-references-on-the-topic-of-space-exploration) - StackExchange list of books, manuals, courses, and more.
* [Space Jargon Cheatsheet](https://github.com/LunCoSim/lunco-space-jargon) – list of space-related terms and jargon

### Space Hackathons and Challenges

* [ActInSpace](https://entreprises.cnes.fr/fr/actinspace) - A hackathon about space app, every even year, launched by the french CNES.
* [Space Apps Challenge](https://www.spaceappschallenge.org/) - NASA-led initiative organized in collaboration with Booz Allen Hamilton, Mindgrub and SecondMuse.

### Working Groups

* [Open Source Satellite](https://www.opensourcesatellite.org/) - Ecosystem for sharing ideas and creating a "highly capable, flexible and affordable open source microsatellite platform." Founded by "a team of international space experts" dedicated to open source.

## Data

### Analytics & Visualization

* [obdh.space](https://obdh.space/) - An interactive, all-in-one space data platform with charts and live statistics about satellites, launches and more, updated every day.
* [Orbit Codex](https://orbitcodex.com) - An open browser-based directory of 14,000+ spaceflight entities (satellites, launches, agencies, astronauts, landing sites, missions) paired with a CesiumJS 3D viewer. Aggregates The Space Devs, JPL Horizons, CelesTrak, Space-Track, and ESA DISCOS into a single interactive interface.
* [Satcat.com](https://satcat.com) - Satcat is a web application by Kayhan Space that provides search, visualizations, and orbital design tools

### Astronomy Data

* [Canadian Astronomy Data Centre](http://www.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/) - CADC is a Science Platform for data-intensive astronomy with many astronomy data products.
* [ESO Science Archive Facility](http://archive.eso.org/cms.html)
* [Gaia Data Releases](https://www.cosmos.esa.int/web/gaia/release)
* [NASA Space Science Data Coordinated Archive](https://nssdc.gsfc.nasa.gov/)
* [SIMBAD Astronomical Database](http://simbad.u-strasbg.fr/simbad/) - The purpose of Simbad is to provide information on astronomical objects of interest which have been studied in scientific articles.
* [The Sloan Digital Sky Survey](https://www.sdss.org/) - Three-dimensional maps of the Universe

### Data Directories

* [api.nasa.gov](https://api.nasa.gov/) - NASA's API portal
* [Data.gov - NASA](https://catalog.data.gov/dataset?organization=nasa-gov) - The US Federal government's open data portal page for NASA data sets. If you search by Bureaus, Organizations, or Publishers, you'll find additional space-related data sets from NASA/GSFC, NOAA, the Space Science Technology Directorate, selected universities, and more.
* [data.nasa.gov](https://data.nasa.gov/) - Continually growing catalog of publicly available NASA datasets, APIs, visualizations, and more
* [images.nasa.gov](https://images.nasa.gov/) - Search NASA's informational image and video archive
* [MAST](https://archive.stsci.edu/index.html) - A NASA-funded site that provides astronomical data archives focused on scientific data sets in the optical, ultraviolet, and near-IR.
* [Orbit Sentinel](https://www.viventine.com/orbit-sentinel/) - Searchable database and API of 950K+ space regulatory filings from the FCC, ITU, UNOOSA, and FAA-AST, with an open-source MCP server for AI-assistant access.
* [Small Satellite Information Search](https://s3vi.ndc.nasa.gov/) - NASA's federated search portal for small spacecraft parts, technologies and conference proceedings.

### Data Wrangling Tools

* [orbital-cotwo-web](https://github.com/chronos-pramantha/orbital-cotwo-web) - A data processing pipeline and web server that can dump [HDF5](https://earthdata.nasa.gov/esdis/eso/standards-and-references/hdf5) files from NASA's [Orbital Carbon Observatory 2](https://www.nasa.gov/mission_pages/oco2/index.html) mission into an SQL database.
* [pyspaceweather](https://github.com/ben-n93/pyspaceweather) - A Python wrapper for getting space weather data from Australia's Bureau of Meteorology.
* [SETU](https://github.com/pragyaangaur/SETU) - Forecasts geomagnetically induced currents in the North East Indian power grid from space weather data. Its live nowcast issued 114 forecasts with no false alarms.

### Earth

* [Bhuvan](https://bhuvan.nrsc.gov.in/bhuvan_links.php) - ISRO's Geoportal
* [Copernicus Open Access Hub](https://scihub.copernicus.eu/) - The Copernicus Open Access Hub provides complete, free and open access to Sentinel-1, Sentinel-2, Sentinel-3 and Sentinel-5P user products.
* [Earth on AWS](https://aws.amazon.com/earth)
* [earthdata.nasa.gov](https://earthdata.nasa.gov/earth-observation-data) - Portal to NASA's Earth observation data
* [EarthBrowser](https://earthbrowser.com/) - Interactive 3D globe with live weather radar, satellite lightning, hurricanes, earthquakes, wildfires, aurora forecasts, real-time CelesTrak satellite/ISS tracking, and Moon/Sun views.
* [EOS Land Viewer](https://eos.com/products/landviewer/) - A free GIS database of the most widely used satellite images.
* [ESA's Earth Online](https://earth.esa.int/eogateway/)
* [ESA's GEOSS Portal](http://www.geoportal.org/) - Query for Earth imagery across a suite of space systems
* [Global Forest Watch Open Data Portal](http://data.globalforestwatch.org/) - Identify areas of tree cover loss and gain
* [Google Earth](https://earth.google.com/)
* [Google's Earth Engine](https://developers.google.com/earth-engine/datasets) - Earth Engine's public data archive includes more than forty years of historical imagery and scientific datasets, updated and expanded daily.
* [High Definition Earth-Viewing System (HDEV)](https://eol.jsc.nasa.gov/ESRS/HDEV/) - Realtime stream of Earth from the ISS
* [Landsat data sources](https://landsat.gsfc.nasa.gov/data/where-to-get-data/)
* [Maxar Open Data Program](https://www.maxar.com/open-data/) - Maxar releases limited open data during major crisis events.
* [MetaEarth](https://github.com/bair-climate-initiative/metaearth) - Download any remote sensing data from any provider using a single config.
* [Moonshine](https://moonshineai.readthedocs.io) - Machine learning models pretrained on remote sensing data.
* [NASA Land-Cover and Land-Use Change (LCLUC) Program](http://lcluc.umd.edu/content/data-initiatives)
* [National Environmental Satellite Data and Information Service](https://www.nesdis.noaa.gov/) - Explore NOAA satellite maps and imagery in 2D and 3D.
* [NIMBO Earth Online](https://nimbo.earth/earth-online/) - Compare monthly satellite basemaps side by side or as a time-lapse. View global 10 m Sentinel-2 mosaics and, where available, 2.5 m RGB imagery derived by super-resolution. Interactive comparisons require a free account.
* [NOAA Data Access Viewer](https://coast.noaa.gov/dataviewer/#/)
* [Office for Coastal Management's Digital Coast](https://coast.noaa.gov/digitalcoast/data/)
* [Planet API](https://developers.planet.com/docs/api/) - Programmatic support for searching, clipping, ordering, and viewing satellite imagery on a map. Currently offers a free plan with access to low-resolution imagery worldwide.
* [Remotepixel](https://remotepixel.ca/) - A collection of tools, including the RemotePixel Viewer, Satellite Search tool, and Disasterwatch, for exploring and downloading satellite imagery, maintained by one hardworking volunteer.
* [Sentinelhub](https://www.sentinel-hub.com/explore/) - ESA's EO Browser and Sentinel Playground offer a complete archive of Sentinel-1, Sentinel-2, Sentinel-3, Sentinel-5P, ESA's archive of Landsat 5, 7 and 8, global coverage of Landsat 8, Envisat Meris, MODIS, Proba-V and GIBS products in one place.
* [USGS EarthExplorer](https://earthexplorer.usgs.gov/) - A tool that provides users the ability to query, search, and retrieve satellite images, aerial photographs, and cartographic products from several sources
* [Visible Earth](https://visibleearth.nasa.gov/) - A catalog of NASA images and animations of our home planet
* [Worldview](https://worldview.earthdata.nasa.gov/) - A NASA app that provides the capability to interactively browse over 800 global, full-resolution satellite imagery layers and then download the underlying data
* [Yale's Center for Earth Observation](https://yceo.yale.edu/image-sources) - A directory of imagry and data sources.

### Extrasolar Planets

* [exostab](https://github.com/mimitoz62/exostab) - Hill spacing, angular momentum deficit and N-body (REBOUND/MEGNO) stability indicators for known multi-planet systems from the NASA Exoplanet Archive
* [Kepler Confirmed Planets Information](https://archive.stsci.edu/kepler/published_planets/search.php)
* [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/docs/data.html)
* [Open Exoplanet Catalogue](http://www.openexoplanetcatalogue.com/) - an open source database of all discovered extrasolar planets
* [The Extrasolar Planets Encyclopaedia](http://exoplanet.eu/)

### Launches

* [Launch Dashboard API](https://github.com/shahar603/Launch-Dashboard-API) -  Open Source REST API for rocket launch telemetry
* [Launch Library 2](https://thespacedevs.com/llapi) - A free to use API with rocket launches, astronauts, events, etc. that application developers can use. It is the successor of the original Launch Library and Space Launch Now APIs. As it is maintained by [The Space Devs](https://thespacedevs.com/), news and support are provided on their [Discord server](https://discord.gg/wxEGcWXbsD).
* [Launches and the satellites they carried](https://mcval.org/launches/data) - Every orbital and suborbital launch since Sputnik and every payload in CelesTrak's catalogue, each satellite linked to its launch by COSPAR number, with users and operators from GCAT. Two CSVs, CC BY 4.0, rebuilt weekly.
* [RocketLaunch.Live](https://www.rocketlaunch.live/api) - JSON API of upcoming and past rocket launches, hand-curated in real time, with launch windows, vehicles, pads, missions, and est. dates for unscheduled launches. Free tier returns the next 5 launches.
* [Unofficial SpaceX REST API](https://docs.spacexdata.com/) - Open Source REST API for rocket, core, capsule, pad, and launch data

### Solar System Data

* [Asterank](http://www.asterank.com/) - Asterank is a scientific and economic database of over 600,000 asteroids.
* [astorbDB](https://asteroid.lowell.edu/) - A database of orbital elements and observed physical properties (when available) for all known minor planets in the Solar System.
* [IAU Minor Planet Center](https://minorplanetcenter.net/data) - Clearing house for observations of asteroids and other smaller solar system bodies
* [LROC QuickMap](https://quickmap.lroc.asu.edu) - Quality 2D and 3D maps of the moon
* [NASA's Planetary Data System](https://pds.jpl.nasa.gov/) - A long-term archive of digital data products returned from NASA's planetary missions
* [NASA's Solar System Treks](https://trek.nasa.gov/) - Access surface elevation profiles, sun angles, 3D print files, and VR experiences in our solar system
* [Planetary Atlas](https://planetatlas.org) - Zoomable maps of 14 worlds built from open NASA, USGS, ESA and JAXA imagery, with IAU nomenclature and surface mission landing sites
* [planetary-dem-to-stl](https://github.com/SimplySolid3D/planetary-dem-to-stl) - Turns any area of the Moon or Mars into a 3D-printable STL from NASA LOLA and MOLA elevation data
* [PSR-Net](https://psr-net.vercel.app/psr/) - Recovers terrain inside the Moon's permanently shadowed craters from Chandrayaan-2 OHRC images, with a seven-stage pipeline and a trained network that run in the browser ([source](https://github.com/AtharvaLakhe/PSR-Net))
* [SpaceMiningData](https://spaceminingdata.com/) - Source-linked records of space-resource missions, companies and laws, separating what has been demonstrated from what is only planned, with CSV and JSON downloads and a 3D Moon.

#### Orbits

* [Celestrak](http://celestrak.com) - Celestrak is the world's oldest source for orbital element sets (and related software and educational materials).
* [JPL's HORIZONS](https://ssd.jpl.nasa.gov/horizons.cgi) - Generate ephemerides for solar-system bodies
* [Space Physics Data Facility](https://spdf.gsfc.nasa.gov/data_orbits.html) - Web-based services for survey and high resolution data and trajectories

### Space News

* [Spaceflight News API](https://spaceflightnewsapi.net/) - A free to use API with space-related news articles that application developers can use. As it is maintained by [The Space Devs](https://thespacedevs.com/), news and support are provided on their [Discord server](https://discord.gg/wxEGcWXbsD).

## Spacecraft

### Full Satellites

* [Quetzal-1](https://github.com/Quetzal-1-CubeSat-Team) - Quetzal-1 was a 1U CubeSat developed by an engineering team from Universidad del Valle de Guatemala (UVG). Quetzal-1 operated successfully in space for 211 days.
* [SUCHAI-2](https://gitlab.com/spel-uchile/suchai-2-software) - SUCHAI 2, 3, and PlantSat were 3U CubeSats developed at the Space and Planetary Exploration Laboratory (SPEL) of the University of Chile. This is the complete flight software and ground software used for these satellites.
* [BIRDS Series](https://github.com/BIRDSOpenSource) - The BIRDS program, developed by Kyushu Institute of Technology, is an educational initiative focused on CubeSat development. The repository serves as a central hub for open-sourcing files, code, and designs from the BIRDS program, enabling other entities to utilize and contribute to the advancement of CubeSat technology. 

### General Software

* [European Space Agency GitHub Repository](https://github.com/esa)
* [European Space Software Repository](https://essr.esa.int/)
* [Hack-A-Sat Resource Library](https://github.com/deptofdefense/hack-a-sat-library) has links, videos, and other resources about aerospace security.
* [Hackaday.io Satellite Projects](https://hackaday.io/list/4321-satellite-projects)
* [Public Domain Aeronautical Software](http://www.pdas.com/aerosoft.html)
* [software.nasa.gov](https://software.nasa.gov/) and [code.nasa.gov](https://code.nasa.gov/)

### Ground Stations

* [FoxTelem](https://www.g0kla.com/foxtelem/) - FoxTelem is used by a network of ground stations to retrieve the telemetry and experiment data from the Fox Satellites.
* [GRID](https://www.gridgs.com/) - Commercial network of satellite groundstations with simple to use [Python SDK](https://github.com/5OKB/grid-python-sdk).
* [Open Satellite Project](https://limemicro.com/community/open-satellite-project/) - Ongoing effort to develop open-source software for the receipt and decoding of satellite data using software-defined radio (SDR) hardware
* [Phase 4 Ground](https://github.com/phase4ground) - Open source digital broadband satellite and terrestrial radio systems, part of Open Research Institute
* [SatNOGS](https://satnogs.org/) - A global network of satellite ground stations, designed as an open source participatory project
* [TinyGS](https://tinygs.com/) - Open network of ground stations to receive and operate LoRa satellites using cheap and versatile modules

### Mission Control

* [COSMOS](https://openc3.com/) - Open source mission control and satellite test & development framework
* [Open MCT](https://github.com/nasa/openmct) - Ames's next-generation mission control framework for visualization of data on desktop and mobile devices.
* [pluto-ecss](https://github.com/stzifkas/pluto-ecss) - Transpiler and runtime for PLUTO (ECSS-E-ST-70-32C), the standardised spacecraft operations procedure language. Compiles procedures to readable Python; includes a CLI and a browser playground.
* [Yamcs](https://yamcs.org) - Open source mission control framework (works also as backend for OpenMCT).

### Mission Design

* [Copernicus](https://www.nasa.gov/general/copernicus/) - Copernicus, a generalized spacecraft trajectory design and optimization system, is capable of solving a wide range of trajectory problems such as planet or moon centered trajectories, libration point trajectories, planet-moon transfers and tours, and all types of interplanetary and asteroid/comet missions. (NASA)
* [Delta V calculator for LEO/MEO/GEO injection](http://www.satsig.net/orbit-research/delta-v-geo-injection-calculator.htm)
* [Flight Club](https://www2.flightclub.io/) - Orbital launch simulator and trajectory visualisation software
* [FreeFlyer](https://ai-solutions.com/freeflyer/) - A software application for space mission design, analysis, and operations.
* [GMAT](https://sourceforge.net/projects/gmat/) - The General Mission Analysis Tool (GMAT) is a space trajectory optimization and mission analysis system (NASA)
* [GO by ienai SPACE](https://go.ienai.space) - A software tool which allows for general design and optimization of missions with electric propulsion systems.
* [NASA Ames Research Center Trajectory Browser](https://trajbrowser.arc.nasa.gov/traj_browser.php) - A tool to find spacecraft trajectories to planets and small-bodies
* [Nyx](https://github.com/nyx-space/nyx) - Nyx is a high fidelity astrodynamics toolkit for mission design and orbit determination in Rust and Python, used on several lunar missions.
* [Open Space Toolkit](https://github.com/open-space-collective/open-space-toolkit) - Collection of versatile software libraries for space engineering applications (e.g., environment modeling, orbit and access computation).
* [OTIS](https://software.nasa.gov/software/LEW-20403-1) - Optimal Trajectories by Implicit Simulation is a general purpose 3DOF trajectory simulation and optimization software package that is focused on the optimization of aerospace vehicle trajectories and associated vehicle design parameters. (NASA)
* [poliastro](https://github.com/poliastro/poliastro) - Poliastro is an open source pure Python package dedicated to problems arising in Astrodynamics and Orbital Mechanics. Focuses on interplanetary design.
* [Satellite Eclipse Calculator](https://github.com/MdialloC19/satellite-eclipse-calculator) - Open-source Java/Orekit API that calculates when a TLE-propagated satellite enters and exits Earth's umbra within a requested time window. Intended for satellite power and battery simulations; includes reproducible orbit benchmarks, while independent eclipse-timing validation is ongoing.
* [Space Water Logistics](https://github.com/SpaceOceanCorp/space-water-logistics) - Open Python models for water in space: crew water loop and resupply mass, lunar settlement water depletion and import demand, and Earth vs lunar water delivery gear ratios, built on public NASA and published data.
* [SPENVIS](https://www.spenvis.oma.be/) - SPENVIS is ESA's SPace ENVironment Information System, a web interface to models of the space environment and its effects; including galactic cosmic rays, solar energetic particles, natural radiation belts, plasmas, gases, meteoroids and debris.
* [SPICE](https://naif.jpl.nasa.gov/naif/toolkit.html) - Ephemerides library used by JPL for their missions. [SpiceyPy](https://github.com/AndrewAnnex/SpiceyPy) is a Python wrapper.
* [SpOCK](https://github.com/deflorio/SpOCK/) - The Spacecraft Orbital Computations Kit is an open source tool for spacecraft mission analysis and simulation.
* [Systems Tool Kit (STK)](https://www.agi.com/products/stk) - Simulate missions and create reports, graphs, and 3D animations (paid). From Analytical Graphics, Inc.

### Simulation

* [42](https://software.nasa.gov/software/GSC-16720-1) - Attitude and trajectory simulation of Spacecraft (NASA)
* [Basilisk](https://github.com/AVSLab/basilisk) - C/C++ astrodynamics and attitude control simulation (includes Python scripting).
* [Gazebo](https://github.com/osrf/gazebo) - Robotics simulator often used for planetary rovers
* [LunCo](https://lunco.space) – An open-source full-cycle  Lunar Colony & space operations sim tool for engineers and enthusiasts
* [NodalArc](https://github.com/dotchance/nodalarc) - Satellite network emulator running real Linux routing stacks (FRR with IS-IS, OSPF, BGP, and MPLS) against moving LEO topology. Each satellite is a Linux network namespace; orbital mechanics drive interface state, link latency, and ground-station handoffs.
* [NOS3](https://github.com/nasa/nos3) - NASA Operational Simulator for Small Satellites
* [OpenFLUME](https://github.com/OpenFLUME/OpenFLUME) - Open-source thermo-fluid network solver (GFSSP / SINDA-FLUINT class) for propulsion feed systems, tank pressurization and blowdown, and cryogenic chilldown, with validation reports against NASA benchmarks. Use the no-install browser UI, the TypeScript library, or the Python package (`pip install openflume`).
* [Orbital Compute](https://github.com/ShipItAndPray/orbital-compute) - Satellite constellation compute simulator with orbital mechanics, power/thermal, eclipse-aware scheduling, ISL networking, radiation, data pipeline, cost modeling, and interactive web demos.
* [Space Robotics Bench](https://github.com/AndrejOrsula/space_robotics_bench) - Simulation environments and tasks for developing and validating autonomous systems in orbital and planetary robotics scenarios.
* [space-ml-sim](https://github.com/orbital-sim-lab/space-ml-sim) - Simulate AI inference on orbital satellite constellations under space radiation. PyTorch/ONNX fault injection, TMR & distributed fault tolerance, ground station/ISL network modeling, link budget, ECSS/MIL-STD report generation, 7 hardware chip profiles. Python.
* [Trick](https://github.com/nasa/trick) - End-to-end physics simulation package, useful for simulating missions (but requires orbital dynamics models). C, C++, with Python (SWIG) interface.

### Spacecraft Hardware

* [FossaSat-1](https://fossa.systems/fossasat/) - Hardware designs and software for the FossaSat-1 Pocketqube satellite ([GitHub](https://github.com/Bambofy/FossaSat-1))
* [NASA Outgassing Db](https://data.nasa.gov/resource/r588-f7pr.json) - A dataset of materials intended for spacecraft use from the Goddard Space Flight Center, the Stanford Research Institute, and the Jet Propulsion Laboratory.
* [Oresat](https://github.com/oresat) - An open source cubesat developed at Oregon Small Satellite Project.
* [ProjectInertia](https://github.com/chrismolli/ProjectInertia) - An open source hardware platform to achieve a FRAM-based radiation-tolerant microcontroller for space application. The firmware is being developed in Rust.
* [PyCubed](https://www.notion.so/PyCubed-4cbfac7e9b684852a2ab2193bd485c4d) - An Open-Source, Radiation-Tested CubeSat Framework Programmable Entirely in Python.
* [Qubik](https://gitlab.com/librespacefoundation/qubik) - Open source software and hardware pocketqube satellite
* [Radiation Test Database](http://radwg.web.cern.ch/content/radiation-test-database) - Radiation test results for many components.
* [SatSearch](http://satsearch.co), [CubeSatShop](https://www.cubesatshop.com/) - Search engines for satellite parts and their datasheets
* [The AMSAT CubeSat Simulator Project](http://cubesatsim.org/) - a low cost satellite emulator that runs on solar panels and batteries, transmits UHF radio telemetry, has a 3D printed frame, and can be extended by additional sensors and modules.
* [Vesper](https://vesperastro.com) - Vesper is a free spacecraft system design & analysis toolkit, and a spacecraft hardware library.
* [whobuildsit](https://whobuildsit.com) - Free comparison tables of 1,700+ satellite and rocket parts from 330+ makers, with the source of every figure, published prices where makers show them, and an MCP server for AI assistants.

#### GNSS Receivers

* [libswiftnav](https://github.com/swift-nav/libswiftnav) and [libsbp](https://github.com/swift-nav/libsbp) (Swift binary protocol for communicating with receiver hardware)

#### Radios

* [LFR transceiver](http://lfradio.space/) - Little Free Radio (LFR) is an open source, command, telemetry, and data radio for cubesats.
* OpenLST transceiver [hardware](https://github.com/OpenLST/openlst-hw) and [firmware](https://github.com/OpenLST/openlst) - OpenLST is an open source, proven radio design for communicating with remote instruments, vehicles, and stations using low-cost commercial components. Based on Planet Labs' telemetry/command radio.

#### Star Trackers

* [MIT Tetra](https://github.com/brownj4/Tetra) and its fork, [ESA Tetra](https://github.com/esa/tetra3) - Open source star tracker which relies more extensively on hashes for faster lookups
* [Oresat star tracker](https://github.com/oresat/oresat-star-tracker) - Open star tracker hardware [with software](https://github.com/oresat/oresat-star-tracker-software), based on UPNanosatLab's [openstartracker](https://github.com/UBNanosatLab/openstartracker) (which doesn't compile or have hardware)

### Spacecraft Software

* [cFS Basecamp](https://github.com/cfs-tools/cfs-basecamp) - Provides a lightweight environment to help you learn NASA’s cFS and create app-based solutions for your projects. The built-in hands-on tutorials shorten the path to productivity.
* [Core Flight System](https://github.com/nasa/cfs) - NASA portable and extendable flight software framework with extensive flight heritage and a growing suite of applications and platform ports
* [FossaSat-1](https://fossa.systems/fossasat/) - Hardware designs and software for the FossaSat-1 Pocketqube satellite ([GitHub](https://github.com/Bambofy/FossaSat-1))
* [JPL F Prime](https://github.com/nasa/fprime) - F Prime (FÊ¹) is a component-driven framework that enables rapid development and deployment of spaceflight and other embedded software applications, originally developed at the Jet Propulsion Laboratory.
* [KubOS](https://www.kubos.com/kubos/) - An open-source flight software framework for satellites
* [LibreCube](https://librecube.org/) - Open source space and Earth exploration. Defining a generic architecture of system of systems that have standardized interfaces makes it possible to combine and reuse elements for various applications
* [Linux4Space](https://linux4space.org/) - Open source Yocto based Linux distribution suitable for space applications
* [NanoSat MO Framework](http://nanosat-mo-framework.github.io) - A software framework for nanosatellites based on the latest CCSDS standards. Developed by ESA and used in OPS-SAT mission ([GitHub](https://github.com/esa/nanosat-mo-framework))
* [OpenSatKit](https://github.com/OpenSatKit/OpenSatKit) - A complete [Core Flight System](https://github.com/nasa/cfs) training and application development environment that includes [COSMOS](https://cosmosrb.com/) and [42](https://software.nasa.gov/software/GSC-16720-1)
* [SatCat5](https://github.com/the-aerospace-corporation/satcat5) - A mixed-media Ethernet switch for connecting smallsat payloads
* [Space ROS](https://github.com/space-ros/space-ros) - ROS 2-based framework for space robotics software, testing, and interoperability.
* [SUCHAI FS](https://gitlab.com/spel-uchile/suchai-flight-software) - The SUCHAI Flight Software is a FOSS framework for developing flight and ground software for nanosatellites. It has been used in the SUCHAI-1, SUCHAI-2, SUCHAI-3 and PlantSat CubeSat missions.
* [SYNOPSIS](https://github.com/NASA-AMMOS/synopsis) - NASA-AMMOS framework for onboard data-product generation and downlink prioritization, including autonomous science products and cFS integration.
* [UPSat](https://upsat.gr/) - Open source satellite software and hardware

#### Legacy

* [Apollo 11 Guidance Code](https://github.com/chrislgarry/Apollo-11) - Original Apollo 11 Guidance Computer (AGC) source code for the command and lunar modules

### Tracking & Orbit Determination

* [AstriaGraph](http://astria.tacc.utexas.edu/AstriaGraph/) - Open source data and visualization of all known objects in Earth’s orbit
* [Astro::Coord::ECI::TLE](https://metacpan.org/pod/Astro::Coord::ECI::TLE) - Perl implementation of NORAD progation models
* [azmth](https://azmth.space/) - A web-based, real-time 3D satellite tracker that propagates ~15,000 active satellites via SGP4 in the browser, with pass predictions for any location, orbital data, and filtering by country and orbit type.
* [Gpredict](http://gpredict.oz9aec.net/) - Open source, real-time satellite tracking and orbit prediction application.
* [ISSview](https://issview.com) - Simulated live view from the International Space Station, propagating its position via SGP4 and rendering the ground below in real time with live weather, city lights, and aurora.
* [jspredict](https://github.com/nsat/jspredict) - A Javascript port of the popular predict satellite tracking library.
* [KeepTrack](https://keeptrack.space) - Open-source TypeScript and WebGl app for visualizing satellites, radars, telescopes, missiles, and breakups.
* [Orb Calc](https://github.com/wselwood/orbcalc) - Generate positions of objects from orbital parameters.
* [Orbinauts](https://orbinauts.com) - Live satellite tracking map with pass predictions for any location and naked-eye pass times for cities worldwide, a schedule of upcoming rocket launches with an orbit sketch that draws where a launch flies over in its first orbits, and Space-Track's close-approach reports. Its data is also available through a REST API with a free, key-less tier ([OpenAPI docs](https://api.orbinauts.com/v1/docs)).
* [Orbit Determination Tool Kit (ODTK)](https://www.agi.com/products/odtk) - Processes traditional and non-traditional measurements using a sequential filter & matched smoother to generate orbits with realistic covariance (paid). From Analytical Graphics, Inc.
* [Orbital Object Toolkit](https://github.com/thkruz/ootk) - TypeScript port of python-sgp4 plus additional features for working with TLEs, satellites, and sensors.
* [Orbital Radar](https://orbitalradar.com) - A real-time, browser-based satellite tracking and space situational awareness platform. Visualises every catalogued object in Earth orbit on an interactive 3D globe using TLE data, with constellation filtering, live re-entry forecasting, conjunction screening, and a space encyclopaedia.
* [OrbitalWiki](https://orbitalwiki.com) - Public satellite catalog fusing CelesTrak, GCAT, and Wikidata into one source-cited dataset of ~16,000 objects, with a free REST API.
* [OrbitNight](https://orbitnight.com) - Free browser-based satellite tracker: a live map of every catalogued object propagated with SGP4 in the browser, naked-eye pass predictions and alerts for any city, a sky radar with Doppler correction and Web Serial rotator/radio control for amateur radio, plus launch, re-entry and Starlink-train pages.
* [Orekit](https://www.orekit.org) - An accurate and efficient core layer for space flight dynamics applications written in Java.
* [perturb](https://github.com/gunvirranu/perturb) - A modern C++ library for SGP4 orbit propagation of TLEs
* [Predict](https://github.com/shupp/Predict) - PHP implementation of the SGP4 and SDP4 models for prediction, based on [Gpredict](http://gpredict.oz9aec.net/)
* [python-sgp4](https://github.com/brandon-rhodes/python-sgp4) - Python implementation of most recent version of the SGP4 satellite tracking algorithm
* [satellite.js](https://github.com/shashwatak/satellite-js) - A library to make satellite propagation via TLEs possible on the web. Provides the functions necessary for SGP4/SDP4 calculations, as callable javascript. Also provides functions for coordinate transforms.
* [SatGuard](https://github.com/cesabici-bit/satguard) - Open-source satellite conjunction assessment pipeline with SGP4 propagation, collision probability (Foster/Chan/Alfano), CDM generation, and interactive 3D CesiumJS globe. Python, MIT licensed.
* [SIMPLETON](https://github.com/Salad109/SIMPLETON) - All-vs-all conjunction screener inspired by and validated against CelesTrak SOCRATES. Scans the entire catalog in under 30 seconds on consumer hardware.
* [Space-Track.org](https://www.space-track.org/documentation#api) - Programmatic access to Two-Line Elements, Orbital Mean-Elements, satellite catalog information, space debris, and more.
* [spacedata](https://github.com/oscarjpicazo/spacedata) - AI-friendly CLI aggregating public space data — orbital elements with derived perigee/apogee/period, satellite catalog, conjunction and launch data from CelesTrak, Space-Track and Launch Library 2 — as single JSON documents with built-in caching and upstream rate-limit protection.
* [Velocity](https://github.com/AndrewCTF/velocity) - Self-hosted, open-source 3D globe that propagates CelesTrak elements with SGP4 and shows satellites alongside live aircraft and ships, recording every position so any moment can be replayed. No API keys.
* [Where the ISS at?](https://wheretheiss.at) - Real time tracking of the International Space Station, with email push notifications for upcoming passes and a REST API for integrations.  Based on [Predict](https://github.com/shupp/Predict)
<!-- End Links (do not remove me) -->


## License

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [The Orbital Index](https://orbitalindex.com/) has waived all copyright and related or neighboring rights to this work.
