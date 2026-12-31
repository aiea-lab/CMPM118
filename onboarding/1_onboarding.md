# Instructions and Framing

Welcome to the AI Explainability and Accountability (AIEA) lab!  We
are so excite to have you a a part of our research 'ohana.  This is the
onboarding information for *all* students in the lab.  (This is
tailored specifically for those students in CMPM 118, but it is also
for new MS, PhD, and interns.)

Please comment or open a pull request if any of this information is out of date.  

# Tasks
- [ ] Get added to the mailing list:
  - New undergrads (auditors): https://groups.google.com/a/ucsc.edu/g/aiea-auditors-group
    - Note that if you were a prospective student, you were likely on
      the
      https://groups.google.com/a/ucsc.edu/g/aiea-prospectives-group.
      You can remove yourself from the prospectives group to save some
      space in your inbox.
  - New MS students: https://groups.google.com/a/ucsc.edu/g/aiea-ms-group
  - New PhD students:  https://groups.google.com/a/ucsc.edu/g/aiea-phds-group
- [ ]  Read and agree to the [group syllabus](https://docs.google.com/document/d/1QTqZ4DMjIJ-zHJV986Nsc74gApt35rkSOX7EtuEkzbk/edit?usp=sharing)
  - [ ]  Ask any questions to @leilani9567 on discord
  - [ ]  Feel free to add suggestions in comments
- [ ] Get added to the group [Notion](https://app.notion.com/invite/6d00213ee462ce431deae8a7ad45edfc03bd44c0)
- [ ] Add yourself to the Notion members database:
  [Members](https://www.notion.so/16e0927aad754d5b996ca393d231ac08?pvs=21)
  - [ ]  Choose the template that corresponds to your level
    (undergrad, MS or PhD) and fill out the information in the
    template to the best of your ability with what you are
    comfortable sharing.  (This is used internally in the lab and
    will not be shared outside of our Notion namespace).
  - [ ]  Add your start date for the `Joined` firld.
  - [ ]  Add the status:
    - `auditor` if you are a new undergraduate student.
    - `active` if you a new MS/PhD student
    - `intern` if you a high school volunteer. 
  - [ ]  Add your end date (if known).  This is the intended graduation date.
  - [ ] Enter your preferred name in `name`.
  - [ ] Enter your UCSC email address in `email`. If your UCSC account
    is pending, update this field as soon as it is activated.
  - [ ] Enter your Discord username in `discord name`. Use the username
    from your Discord profile, even if your lab server nickname differs.
  - [ ]  Add your project if known
  - [ ]  Optional: Add a photo of yourself to the cover image.
    - Note that this is especially helpful for the [members gallery view](https://app.notion.com/p/aiea/16e0927aad754d5b996ca393d231ac08?v=da03c7fb189b43bfa8351314e93e9a94&source=copy_link)
      view: 
  - [ ]  Optional: Give yourself an informative emoji.  (This is the
    most fun part).
- [ ] Fill out the [Quarterly Intake Form](https://app.notion.com/p/aiea/2d2c03a14c2c818f851bc3449b5811e0?pvs=106).
  - Make sure you are logged into Notion.
  - For your project, add `Auditors (onboarding)`: [project page link](https://app.notion.com/p/aiea/Auditors-Onboarding-447c03a14c2c806984b1e803ed2972ee?v=e149c8e5348547d9ab7e3360de21d57c&source=copy_link)
- [ ]  Join the [Lab Discord](https://discord.gg/HFtPdvXgu)
  - [ ]  Change your nickname to your name
  - [ ] Introduce yourself and ask for the appropriate role. New undergraduate
    students should request the auditor role.
  - [ ] Reopen your [Notion Members entry](https://www.notion.so/16e0927aad754d5b996ca393d231ac08?pvs=21)
    and check that your `discord name` and `email` are saved and correct.
- [ ]  Sign up for 5 units (this is *not* required for summer students or interns):
  - [ ]  If you are an **undergraduate,** sign up for CMPM 118 by claiming one of the [permission codes](https://docs.google.com/spreadsheets/d/105HL6tArYdd-ug_dA7wJdGV1bDFxRRalV1aDz62cXTo/edit?usp=drive_link) for your quarter
  - [ ]  If you are a graduate student, sign up for a [5 unit independent study](https://grad.engineering.ucsc.edu/independentstudy/)
- [ ]  Add yourself to the AIEA Lab website (you can use the information you added from the internal members page):
  - [ ]  Request to join the AIEA github on discord by filling out the form on the `#requests` channel.  Remember to include your github username. 
  - [ ]  Download [hugo](https://gohugo.io/installation/).
    - For mac, I recommmend doing `brew install hugo`, if you don't have brew installed, you can [download it](https://brew.sh/).
  - [ ]  Checkout or fork the group website: https://github.com/aiea-lab/aiea-lab.github.io
    - To clone the repository, type: `git clone git@github.com:aiea-lab/aiea-lab.github.io.git` on the command line, and then go into the repository with `cd aiea-lab.github.io.git`
  - [ ]  Follow the steps on the README to ensure that that you can run the website locally using `hugo server` (and go to [localhost](http://localhost) to check)
  - [ ]  Create a new branch (which will be turned into a PR and then merged): `git checkout -b [your_name]_auditor` (or whatever you would like to name it).
  - [ ]  Create your group member profile.  Copy one of the existing member profiles, or you can copy the template: `cp archetypes/person.md content/auditor/[your_name].md`
  - [ ]  Edit `[your_name].md`
    - [ ]  Replace `[your_name]` with your name
    - [ ]  Change the `date` to the date you joined the group.
    - [ ]  Make the id your first name (if unique in the group, otherwise add a last initial as well).
    - [ ]  Write any research related interests you have in `interests`
    - [ ]  Change `name=""` to `name=[your_full_name]`
    - [ ]  Add your picture
      1. Copy a square photo of yourself into `static/img/portraits` as `[your_name].jpg`
      2. Replace `[your_name]` in `portraits/[your_name].jpg`
        (Be mindful of the file extension of your image i.e. 'jpg' is not 'jpeg' is not 'JPG')
    - [ ]  Add a short bio for yourself in the `short_bio`
    - [ ]  Add a short name for yourself
      - Make sure your `short_name` is not taken by anyone else!  
    - [ ]  Add a title, e.g., Undergraduate, Masters, PhD, PhD candidate, Collaborator, etc.
    - [ ]  Add socials:
      - [ ]  Add email in `[your_name]@ucsc.edu`
      - [ ]  Add twitter if you have one (otherwise remove it).
      - [ ]  Add google scholar if you have one (otherwise remove it).
      - [ ]  Add your github name
    - [ ]  Add your education (course is the degree you received: PhD, MS, BS).
    - [ ]  Add your role at UCSC (PhD, MS, BS, collaborator).
    - [ ]  Add education with `[[education]] course = "" institution = "" year = 2026`
    - [ ]  Add bio and any other information.
  - [ ]  Test your changes, by running `hugo server` and checking the changes on `localhost`
    - [ ]  Only commit your `[name].md` and image file (which should be located in `static/img/portraits/`
  - [ ]  add your changes to your branch
    - [ ]  `git add ...`
    - [ ]  `git commit -m "Adding [your_name] user profile"`
    - [ ]  `git push`
  - [ ]  If you get a permission denied error while doing `git push`
    - [ ]  Create a new `fork` in aiea-lab.github.io repo
    - [ ]  Clone your fork
    - [ ]  Continue from [step 3] onwards
  - [ ]  Create a pull request to merge into master.  See more here: [Creating a pull request - GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
  - [ ]  (For `forked` repo) Create a pull request to merge into master.
  - Note: your pull requests will be merged by the end of the quarter once you finish all 10 tasks.  
- [ ]  Add the group google calendar: [google calendar](https://calendar.google.com/calendar/u/0?cid=Y19iMzYxYWYyZGVjZDA4ZmE4MWFlZTkyMjMxNjNlMGU5NWMxNDU2MmRkOGZmZDMxYWZhNWRjYzY5MmZiOTgzOTVkQGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20)
- [ ]  Make sure you can access the [group google drive:](https://drive.google.com/drive/folders/14KZ_JnDH_bNm5lx2XlGXVn42W1TMObro?usp=drive_link)

## Final task: Introduce yourself to AIEA

We want to get to know you! Create a graphic for our *Meet AIEA*
series. Everyone makes an introduction. Our [social media lead](https://app.notion.com/p/aiea/Social-Media-Lead-2d3c03a14c2c8036817cd938f8da031c?v=332c03a14c2c80ed9704000c9aef7d92&source=copy_link) will share it on our lab Instagram if you consent. (Note: this is opt-in and *optional*).

- [ ] Open the [Meet AIEA Canva template](https://canva.link/vrr4t6ose1ao5ef)
  and select **Use template** to create your own copy.
- [ ] Replace the sample name, year, major, and institution with yours.
  If you'd like to include a photo, upload it to Canva and drag it into
  the circular frame. Otherwise, use an avatar or your initials.
- [ ] Replace the sample answers with one or two lines for each prompt.
  - **I'm curious about…** What question would you like to explore?
    You don't need a project yet.
  - **Outside of research…** What do you enjoy doing?
  - **A fun fact about me…** What might surprise your labmates?
- [ ] Keep the AIEA logo, colors, and fonts. Check that all the text fits.
  Leave your email and Discord username off the graphic.
- [ ] In Canva, select **Share → Download → PNG**. Save the file as
  `FirstName_LastName_W27.png`.
- [ ] Upload the PNG to [Meet AIEA on the lab Google Drive](https://drive.google.com/drive/folders/1SR_QeGy3UklrK_xwAO9nMBNI0nqM5GpP).
  Lab members with access to the folder can see your graphic.

# Deliverable

- Write one page about getting onboarded to GitHub and any issues or feedback you have.
- Include a link to your uploaded PNG and answer **yes** or **no** to
  “May the AIEA Lab share my introduction on its public Instagram account?”
  We will only consider posting your graphic if you say yes.
- Upload your deliverable to Canvas under Deliverable 1.
