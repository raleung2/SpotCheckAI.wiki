# SpotCheckAI - Pace University Capstone Project

<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/logos/SpotCheckAI%20Logo.png" width="650px" />

***

## Project Description

SpotCheckAI is a full-stack progressive web application (PWA) that can identify suspicious skin lesions as benign or cancerous. Users upload an image to the website and based on the Convolutional Neural Network Model, it will give a percentage of certainty that the model thinks is cancerous or benign. 

SpotCheckAI's chatbot is powered by OpenAI's GPT-3 model and can answer questions regarding the results received or the website.

[View Project Description PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Project%20Description.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/Project%20Description.docx">Download Project Description as Word Document</a>

<a id="raw-url" href="https://raleung2-capstone-spotcheckai.web.app/">View SpotCheckAI's Website</a>

***

## Contributors

<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center"><img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/headshot.png" width="250"><br />Rafferty Leung<br />(<a href="mailto:rafferty.leung@pace.edu">rafferty.leung@pace.edu</a>)<br /><a href="https://www.rafferty-leung.com/">https://www.rafferty-leung.com/</a></td>
  </tr>
</table>

***

## Project Design

SpotCheckAI utilizes Ionic/React for it's frontend framework and Django for its backend. The backend features a one-time passcode (OTP) that can be utilized with any authenticator. The machine learning model is powered by Keras API and Tensorflow. The ChatBot is powered by leveraging OpenAI's API to develop embeddings.

### Client Side

<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/frontend/Home%20Page.png" width="200px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/frontend/Menu.png" width="200px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/frontend/Form-1.png" width="200px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/frontend/Form-2.png" width="200px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/frontend/Chatbot.png" width="200px" />

### Server Side

<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/backend/admin-login.png" width="400px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/backend/admin-interface.png" width="400px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/backend/admin-interface-chatbot.png" width="400px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/backend/upload-backend.png" width="400px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/backend/result-backend.png" width="400px" />
<img src="https://raw.githubusercontent.com/raleung2/SpotCheckAI/main/documents/images/screenshots/backend/chatbot.png" width="400px" />

***

### Languages and Tools

#### Client Side

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" title="HTML" alt="HTML" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" title="CSS" alt="CSS" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" title="Javascript" alt="Javascript" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" title="Typescript" alt="Typescript" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" title="React" alt="React" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ionic/ionic-original.svg" title="Ionic" alt="Ionic" width="120" height="120"/>&nbsp;
<img src="https://user-images.githubusercontent.com/43313420/105893220-1bae8780-6013-11eb-87be-eeac845ecc6f.png" title="Axios" alt="Axios" width="120" height="120"/>&nbsp;

#### Server Side

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" title="Python" alt="Python" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/django/django-plain.svg" title="Django" alt="Django" width="120" height="120"/>&nbsp; 
<img src="https://www.django-rest-framework.org/img/logo.png" title="Django REST Framework" alt="Django REST Framework" width="240" height="120"/>&nbsp; 
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" title="TensorFlow" alt="TensorFlow" width="120" height="120"/>&nbsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/ae/Keras_logo.svg/1200px-Keras_logo.svg.png" title="Keras" alt="Keras" width="120" height="120"/>&nbsp;
<img src="https://seeklogo.com/images/N/numpy-logo-479C24EC79-seeklogo.com.png" title="NumPy" alt="NumPy" width="120" height="120"/>&nbsp;
<img src="https://seeklogo.com/images/M/matplotlib-logo-7676870AC0-seeklogo.com.png" title="Matplotlib" alt="Matplotlib" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" title="Pandas" alt="Pandas" width="120" height="120"/>&nbsp;
<img src="https://opencv.org/wp-content/uploads/2020/07/OpenCV_logo_no_text_.png" title="OpenCV" alt="OpenCV" width="120" height="120"/>&nbsp;
<img src="https://raw.githubusercontent.com/python-pillow/pillow-logo/main/pillow-logo-248x250.png" title="Pillow" alt="Pillow" width="120" height="120"/>&nbsp;
<img src="https://seeklogo.com/images/O/open-ai-logo-8B9BFEDC26-seeklogo.com.png" title="OpenAI" alt="OpenAI" width="120" height="120"/>&nbsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/6/6e/Google_Authenticator_for_Android_icon.svg" title="Google Authenticator" alt="Google Authenticator" width="120" height="120"/>&nbsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/Sqlite-square-icon.svg/256px-Sqlite-square-icon.svg.png?20130711220928" title="SQLite" alt="SQLite" width="120" height="120"/>&nbsp;


#### Other Technologies Used

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/selenium/selenium-original.svg" title="Selenium" alt="Selenium" width="120" height="120"/>&nbsp;
<img src="https://raw.githubusercontent.com/PyCQA/pylint/main/doc/logo.svg" title="Pylint" alt="Pylint" width="120" height="120"/>&nbsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e3/ESLint_logo.svg/648px-ESLint_logo.svg.png?20211012234406" title="Eslint" alt="Eslint" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" title="Github" alt="Github" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" title="Git" alt="Git" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" title="Visual Studio Code" alt="Visual Studio Code" width="120" height="120"/>&nbsp;
<img src="https://colab.research.google.com/img/colab_favicon_256px.png" title="Google Colab" alt="Google Colab" width="120" height="120"/>&nbsp;
<img src="https://cdn-icons-png.flaticon.com/512/5968/5968875.png" title="Jira" alt="Jira" width="120" height="120"/>&nbsp;
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e6/Photopea_logo.svg/1200px-Photopea_logo.svg.png" title="Photopea" alt="Photopea" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/firebase/firebase-plain.svg" title="Firebase" alt="Firebase" width="120" height="120"/>&nbsp;

***

## SpotCheckAI Final Application Artifacts

### Final MVP Demo

[Watch SpotCheckAI MVP Demo](https://youtu.be/ZlA84M-7EZ8)


### Application Manuals

#### Installation Manual

[View Installation Manual as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Installation%20Manual.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/Installation%20Manual.docx">Download Installation Manual as Word Document</a>

#### User Guide

[View User Guide as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/User%20Guide.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/User%20Guide.docx">Download User Guide as Word Document</a>

#### API Documentation

[View API Documentation as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/API%20Guide.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/API%20Guide.docx">Download API Documentation as Word Document</a>

#### SpotCheckAI Technical Paper

[View Technical Paper as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Technical%20Paper.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/Technical%20Paper.docx">Download Technical Paper as Word Document</a>

***


## CS691/CS692 - Spring 2023 Deliverables


### Presentations (Sprint Reviews)

1. [Watch Deliverable 1 Presentation Video](https://youtu.be/qCm0-tPQVZQ) 
<br />1a. [View Deliverable 1 Presentation Slides as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/presentations/Sprint%201%20Presentation.pdf)
<br />1b. <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/presentations/Sprint%201%20Presentation.pptx">Download Deliverable 1 Presentation Slides as PowerPoint</a>
<br />1c. [Watch MVP Demo](https://youtu.be/LEKiQF-oiPE)

1. [Watch Deliverable 2 Presentation Video](https://youtu.be/JM8hvel-LOc) 
<br />1a. [View Deliverable 2 Presentation Slides as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/presentations/Sprint%202%20Presentation.pdf)
<br />1b. <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/presentations/Sprint%202%20Presentation.pptx">Download Deliverable 2 Presentation Slides as PowerPoint</a>
<br />1c. [Watch MVP Demo](https://youtu.be/ZlA84M-7EZ8)


### Sprint Burndown Charts and Completed Tasks

[Sprint 1 Burndown Charts](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Burndown%20Charts.pdf) | [Sprint 1 Completed Tasks](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Completed%20Tasks.pdf)
<br/> 
[Sprint 2 Burndown Charts](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Burndown%20Charts.pdf) | [Sprint 2 Completed Tasks](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Completed%20Tasks.pdf)

### Team Working Agreement

[Team Working Agreement as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Team%20Working%20Agreement.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/Team%20Working%20Agreement.docx">Download Team Working Agreement as Word Document</a>


***

### Architecture Diagram

[Conceptual Architecture Diagram](https://github.com/raleung2/2023S-Leung/blob/main/documents/images/diagrams/Architecture%20Diagram.jpg) | [Sequence Diagram](https://github.com/raleung2/2023S-Leung/blob/main/documents/images/diagrams/User%20Sequence%20Diagram.jpg) | [Use Case Diagram](https://github.com/raleung2/SpotCheckAI/blob/main/documents/images/diagrams/Use%20Case%20Diagram.jpg) | [Class Diagram](https://github.com/raleung2/SpotCheckAI/blob/main/documents/images/diagrams/Class%20Diagram%20-%20Django%20Models.png) | [Process Flow Diagram](https://github.com/raleung2/SpotCheckAI/blob/main/documents/images/diagrams/Process%20Flow%20-%20Chatbot.jpg)


***


## Additional Project Artifacts

### Product Personas
[Persona 1](https://github.com/raleung2/SpotCheckAI/blob/main/documents/personas/Persona%201.pptx)
<br/>
[Persona 2](https://github.com/raleung2/SpotCheckAI/blob/main/documents/personas/Persona%202.pptx)
<br/> 
[Persona 3](https://github.com/raleung2/SpotCheckAI/blob/main/documents/personas/Persona%203.pptx)


### User Stories
[View User Stories Spreadsheet as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/User%20Stories.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/User%20Stories.xlsx">Download User Stories as Excel Workbook</a>

### Acceptance Criteria
[View Acceptance Criteria as PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Acceptance%20Criteria.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/Acceptance%20Criteria.xlsx">Download Acceptance Criteria as Excel Workbook</a>

### Application Test Cases
[View Test Cases PDF](https://github.com/raleung2/SpotCheckAI/blob/main/documents/Testcases.pdf) | <a id="raw-url" href="https://github.com/raleung2/SpotCheckAI/blob/main/documents/Testcases.xlsx">Download Test Cases as Excel Workbook</a>