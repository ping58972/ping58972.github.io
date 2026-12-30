# Nalongsone Danddank — Personal Portfolio Website

This repository contains my personal software-engineering portfolio website, resume links, academic materials, project showcase, and contact/social links.

Website: [https://ping58972.github.io](https://ping58972.github.io)

## What I built

- Designed and maintained a responsive portfolio website with reusable layouts, sections, project cards, navigation, contact information, and social links.
- Organized site content with Jekyll layouts, includes, data files, Markdown configuration, and static assets.
- Built a front-end asset pipeline for Sass/CSS, JavaScript, images, linting, minification, autoprefixing, and local browser synchronization.
- Configured GitHub Pages deployment through Gulp and gh-pages.
- Maintained downloadable resume and academic-record links alongside project documentation.

## Technology stack

- **Languages and markup:** HTML5, CSS3, JavaScript, Sass/SCSS, Markdown, YAML, and Ruby-based Jekyll configuration.
- **Static-site framework:** Jekyll with Kramdown Markdown.
- **Build tools:** Gulp 4, BrowserSync, Sass, Autoprefixer, CleanCSS, Uglify, image minification, and ESLint.
- **Deployment:** GitHub Pages and gh-pages.
- **Site plugins/configuration:** jekyll-minifier, jekyll-sitemap, _config.yml, layouts, includes, data files, and static asset directories.
- **Engineering skills:** responsive web design, componentized templates, asset pipelines, build automation, accessibility-aware HTML structure, documentation, and static-site deployment.

## Experience

The website's Experience section lists my software engineering work and my earlier career as an architectural designer.

| Company | Position | Dates | Location |
| --- | --- | --- | --- |
| BeaconFire Inc. | Full-stack Software Developer | May 2022 – May 2025 | Newark, NJ, USA |
| Infosys Limited | Software Engineer | Dec 2019 – May 2020 | Phoenix, AZ, USA |
| Callison China | Senior Architectural Designer | Feb 2014 – Feb 2016 | Guangdong, China |
| CCDI Group | Architectural Designer | Feb 2012 – Feb 2014 | Shenzhen, Guangdong, China |
| Tianhua Architecture Planning & Engineering Limited | Architectural Designer | Sep 2010 – Feb 2012 | Shenzhen, Guangdong, China |

Experience entries are stored in [`_data/experience.yml`](_data/experience.yml). Each entry has `company`, `url`, `time`, `position`, and up to four description lines (`description1` to `description4`).

## Education

| School | Degree | Dates |
| --- | --- | --- |
| University of Massachusetts Amherst | Master of Science, Computer Science | Sep 2025 – May 2027 (expected) |
| Metropolitan State University | Bachelor of Science, Computer Science | Sep 2019 – May 2022 |
| Century College | Associate of Science, Computer Science | Sep 2016 – Jun 2019 |
| South China University of Technology | Bachelor of Architecture | Sep 2005 – Jun 2010 |

Education entries are stored in [`_data/education.yml`](_data/education.yml). Each entry has `school`, `url`, `time`, `degree`, and optional `location` and `details` lines.

## Skills

The website's Skills section groups my skills into ten categories. Skills added with the January 2027 resume update are marked in **bold**.

- **AI tools:** Codex, Claude Code, DeepSeek, Kimi, OpenClaw, Harness, n8n, LangChain, LangGraph, LangFlow, ComfyUI, **OpenAI API**
- **Languages:** Java, Python, C/C++, **C#**, **Rust**, JavaScript, SQL, HTML/CSS/Sass, JSON, object-oriented programming, design patterns, parallel and multithreaded programming
- **Algorithms and data structures:** BFS, DFS, trees, graphs, hash tables, linked lists, stacks, queues, recursion, dynamic programming, greedy algorithms, informed and uninformed search, genetic algorithms, NP-completeness, Bellman-Ford, Dijkstra, all-pairs shortest paths
- **Frameworks:** Spring Boot, Spring Cloud, Hibernate, JPA, NumPy, pandas, Django, React, Redux, React Native, Angular, Node.js
- **Cloud computing and big data:** AWS (IAM, VPC, ELB, EC2, Lambda, S3, EBS, EFS, RDS, DynamoDB), GCP (Compute Engine, Cloud Storage, Cloud SQL, Filestore), MongoDB, MySQL, **SQLite**, Docker, Hadoop, MapReduce
- **Machine learning and deep learning:** linear and logistic regression, neural networks, CNNs, PyTorch, TensorFlow, Keras, **JAX**, **Transformers**, **self-attention**, **reinforcement learning (PPO)**, **SimCLR**, **RealNVP**, **diffusion models (DDPM)**
- **Tools and networking:** Linux, Bash, Vim, Git, GitHub, Postman, Maven, Jenkins, Webpack, Gulp, JUnit, Mockito, distributed systems, microservices, web services, RESTful APIs, sockets, HTTP, TCP/UDP/IP
- **Robotics (new):** **ROS 2**, **MuJoCo**, **Gazebo**, **LiDAR**, **particle filters**
- **Architectural design (new):** **parametric design**, **BIM**, **facade design**, **construction drawings**, **Revit**, **Rhino**, **Grasshopper**, **AutoCAD**
- **Soft skills (new):** **adaptability**, **creative problem-solving**, **critical thinking**, **clear communication**, **cross-cultural collaboration**

Skills are stored in [`_data/skills.yml`](_data/skills.yml), with one list per category. The template [`_includes/skills.html`](_includes/skills.html) shows the first seven categories in one group and Robotics, Architectural Design, and Soft Skills in a second group. See [Responsive layout](#responsive-layout) for how the columns change with screen width.

## Resume

The current resume is [`NalongsoneDanddank_Resume.pdf`](NalongsoneDanddank_Resume.pdf), updated in January 2027. The website's **View My Resume** link comes from `resume` in [`_config.yml`](_config.yml) and points to the copy on the `gh-pages` branch:

https://github.com/ping58972/ping58972.github.io/blob/gh-pages/NalongsoneDanddank_Resume.pdf

To publish a new resume, replace the PDF with a file of the **same name**, commit it to `main`, and deploy so that `gh-pages` gets the new copy. The link does not need to change.

## Responsive layout

The site has no horizontal page scrolling at any width from 320px to 1600px.

| Screen width | Skills layout |
| --- | --- |
| 1380px and wider | One row of seven categories; the Skills content area is 780px wide instead of the default 650px |
| 901px – 1379px | Grid of 4 columns |
| 631px – 900px | Grid of 3 columns |
| 630px and narrower | Grid of 2 columns; category headings are slightly smaller at 360px and below |

Other phone fixes:

- **Project titles** wrap onto more than one line instead of running past the screen edge. The GitHub icon follows the last word of the title.
- **Intro photo:** on screens 360px and narrower, the left margin of the profile photo is 50px instead of 150px, so the photo fits.

The Skills breakpoints are in [`_scss/partials/_skills.scss`](_scss/partials/_skills.scss), the project title rule is in [`_scss/partials/_other-projects.scss`](_scss/partials/_other-projects.scss), and the intro photo rule is in [`_scss/partials/_intro.scss`](_scss/partials/_intro.scss).

## Recently added projects

These systems-programming projects were added to the Featured Projects section of the website.

| Project | Summary | Technologies |
| --- | --- | --- |
| [Wafer Defect Analyzer](https://github.com/ping58972/wafer-defect-analyzer) | Command-line tool and library that calculates wafer-map yield and groups adjacent defects into clusters with breadth-first search. | C++20, CMake, CTest, ASan/UBSan |
| [Wafer Equipment Simulator](https://github.com/ping58972/wafer-equipment-simulator) | Simulates wafer batches moving through processing chambers, with a producer-consumer scheduler, state machines, fault injection, an HTTP API, and a Windows Forms operator console. | C#, .NET 10, ASP.NET Core, Windows Forms, Python |
| [Robot Sensor Recorder](https://github.com/ping58972/robot-sensor-recorder) | Multithreaded recorder for video, audio, IMU, and status data, with bounded buffering, segmented storage, CRC32 verification, and UDP/serial input. | C++20, Linux, CMake, Docker, Python |
| [Shared-Memory Sensor Bus](https://github.com/ping58972/shared-memory-sensor-bus) | Publish-subscribe middleware that exchanges messages between local processes through a shared-memory ring buffer with zero-copy access and loss detection. | C++20, mmap, IPC, Linux, CMake, Docker |

Featured project cards are stored in [`_data/featured-projects.yml`](_data/featured-projects.yml). To add a project, add an entry with `name`, `url`, `client_code`, `server_code`, `description`, and a `used` list of technologies.

## Local development

```bash
gem install jekyll sass bundler jekyll-minifier jekyll-sitemap
npm install
npm start
```

Build the site:

```bash
npm run build
```

### Styles

Edit the Sass files in [`_scss/`](_scss), not [`css/main.css`](css/main.css). The `sass` Gulp task ([`build/sass.js`](build/sass.js)) compiles `_scss/main.scss` with Sass, Autoprefixer (`last 2 versions`), and CleanCSS, and writes the result to `css/main.css`. Commit the rebuilt `css/main.css` together with the Sass change, because the website loads the compiled file.

```bash
npx gulp sass
```

Deploy the generated Jekyll site:

```bash
npm run deploy
```

## Author

**Nalongsone Danddank** — [GitHub](https://github.com/ping58972) · [LinkedIn](https://www.linkedin.com/in/ping58972)
