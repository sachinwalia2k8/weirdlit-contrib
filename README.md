# WeirdLit Database

A crowdsourced database of books from small and arcane presses, focusing on weird fiction, horror, fantasy, crime, science fiction, and supernatural literature. This database captures information about both active and inactive specialty presses, preserving the legacy of presses that are no longer in business while documenting the exceptional work of active presses that continue to create high-quality, limited edition works of art.

> **💡 New to Git/GitHub?** No problem! You can contribute by simply filling out our template and emailing it to us. See the "Path 2: For Non-Technical Contributors" section below. We'll handle all the technical stuff for you.

## About This Project

WeirdLit is a comprehensive database that documents books from specialized presses that are often difficult to find information about. We document both active and inactive specialty presses—preserving the legacy of presses that are no longer in business, while also providing detailed bibliographic information about active presses that continue to create high-quality, limited edition works of art.

This project relies on the knowledge and contributions of collectors, bibliophiles, and enthusiasts who have first-hand experience with these books.

### Technology Behind WeirdLit

WeirdLit leverages advanced technology to transform raw book images and data into clean, structured information:

- **Text Extraction & OCR** - We use Optical Character Recognition (OCR) technology to extract text from scanned book pages, including table of contents, bibliographies, and story sources. This allows us to automatically process images that contributors provide, even when the source material is messy or imperfect.

- **Machine Learning & AI** - Advanced ML and AI models help clean and structure extracted text, identify patterns, correct errors, and format data consistently. This ensures that information extracted from various sources maintains high quality and accuracy.

- **Image Processing** - Sophisticated image processing techniques enhance scanned images, improve readability, and prepare them for both display and text extraction.

- **Automated Rendering** - Our rendering pipeline automatically converts structured markdown data into beautiful, consistent HTML pages with proper formatting, navigation, and responsive design.

- **Data Processing & Validation** - Automated systems validate contributor submissions, check for completeness, and ensure data consistency across the database.

**The Result:** By combining human expertise from collectors with cutting-edge technology, WeirdLit can transform messy, hard-to-read images and incomplete information into clean, pristine, structured source data that's both accurate and beautifully presented. Contributors don't need to be perfect typists or have flawless images—our technology handles the heavy lifting of extraction, cleaning, and formatting.

### Why WeirdLit When ISFDB Exists?

You might be wondering: "Why create WeirdLit when the Internet Speculative Fiction Database (ISFDB) already exists?" Great question! While ISFDB is an excellent resource for speculative fiction in general, WeirdLit serves a different and complementary purpose:

**ISFDB focuses on:**
- Broad coverage of science fiction, fantasy, and horror across all publishers
- General publication information and bibliographic data
- Large-scale cataloging of works

**WeirdLit focuses on:**
- **Specialized small presses** that may not be well-documented elsewhere (Centipede Press, Ash-Tree Press, Arkham House, etc.)
- **Limited edition books** with detailed physical specifications (binding types, print runs, signatures, paper quality)
- **Collector-oriented information** about specific editions, variants, and physical characteristics
- **Visual documentation** with high-quality images of covers, interiors, and special features
- **Both active and inactive presses**—preserving information about presses that are no longer in business, and documenting the exceptional work of active specialty presses creating high-quality limited editions
- **Community-driven by collectors** who own these books and can provide first-hand, accurate details

**In essence:** ISFDB tells you *what* was published. WeirdLit tells you *exactly what that specific limited edition looks like, feels like, and contains*—information that's crucial for collectors but often missing from general databases.

Both databases serve important but different purposes, and we encourage using both resources!

## What You Can Contribute

Before diving into the how-to, here's what you can contribute:

- **New book entries**: Add information about books not yet in the database
- **Corrections**: Fix errors or add missing information to existing entries
- **Images**: Submit high-quality photos of book covers, interior pages, etc.
- **Additional details**: Expand descriptions, add trivia, or include first publication information

## How to Contribute

We welcome contributions from anyone who has information about books from these presses. **You don't need to be technical to contribute!** Choose the path that works best for you:

### Minimum Skills Required

Before contributing, you should be comfortable with the following at a basic level:

- **Markdown** - Basic understanding of markdown formatting (headings, lists, links). Don't worry - it's simple and we provide templates!
  - Learn Markdown: [Markdown Guide](https://www.markdownguide.org/) | [GitHub Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- **Google Drive** - Ability to upload files to Google Drive folders (we'll provide access)
  - [Google Drive Help](https://support.google.com/drive)
- **Image Processing** - Basic ability to resize images to meet our specifications (see Scanning Best Practices below)
  - **Free Image Optimization Tool**: [ImageOptim](https://imageoptim.com/mac) (Mac) - Free and open source
  - **Paid Image Compression Tool**: [JPEGMini](https://www.jpegmini.com/) - Paid software with free trial
- **Scanning** - Ability to scan book pages using either:
  - A flatbed scanner (recommended - see specifications below), or
  - A phone scanning app (acceptable but not preferred)
  - Scanner Recommendation: [Canon LiDE 120](https://www.canon.com/support/product/scanners/canoscan-lide-series/canoscan-lide-120.html) or similar
- **File Management** - Basic ability to save, name, and organize files on your computer

**Don't worry if you're not an expert!** We provide detailed templates, examples, and instructions. If you can use a computer for basic tasks (email, web browsing, file saving), you have the skills needed to contribute.

### Markdown Editor Suggestions

You can use any text editor to create or edit markdown files. Here are some free options that work well:

**For Mac:**
- **TextMate** - Free, lightweight, great for Markdown - [Download TextMate](https://macromates.com/)
- **IntelliJ IDEA Community Edition** - Free, powerful IDE with excellent Markdown support - [Download IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
- **GitHub's Online Editor** - No installation needed, works directly in your browser after forking - [GitHub Docs: Editing Files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)

**For Windows:**
- **Notepad++** - Free, popular text editor with Markdown syntax highlighting - [Download Notepad++](https://notepad-plus-plus.org/downloads/)
- **EditPlus** - Free text editor with Markdown support - [Download EditPlus](https://www.editplus.com/)
- **IntelliJ IDEA Community Edition** - Free, powerful IDE with excellent Markdown support - [Download IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
- **GitHub's Online Editor** - No installation needed, works directly in your browser after forking - [GitHub Docs: Editing Files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)

**Online (Works on both Mac and Windows):**
- **GitHub's Online Editor** - Once you fork the repository, you can edit files directly on GitHub - [GitHub Docs: Editing Files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)
- **VS Code Online** - Free online version of Visual Studio Code - [VS Code for the Web](https://vscode.dev/)

**Tip:** If you're new to Git/GitHub, using GitHub's online editor is the easiest way to get started - just fork the repo, click "Edit" on any file, make your changes, and create a pull request!

---

## 🚀 Path 1: For Tech-Savvy Contributors

If you're comfortable with Git, GitHub, and Markdown, you can contribute directly:

**Note:** You'll need a GitHub account to contribute this way. If you don't have one, you can [create a free account](https://github.com/join) - it only takes a few minutes.

### Quick Start

1. **Create a GitHub account** (if you don't already have one) - [Sign up here](https://github.com/join)
2. **Fork this repository** on GitHub
3. **Choose your starting point**: 
   - Use [`book-template.md`](book-template.md) for a blank template, or
   - Use [`2001-far-side-lake.md`](2001-far-side-lake.md) as a complete example (represents [this live page](https://www.weirdlit.com/press/ashtree/books/2001-far-side-lake))
4. **Edit the file** using a markdown editor (see "Markdown Editor Suggestions" above) or GitHub's online editor
5. **Fill in the information** about a book you own or know about
6. **Create a Pull Request** with your contribution
7. **Include images** if you have them (upload to Google Drive - see Images section below)

### Using Git

**Prerequisites:** You'll need a GitHub account. [Create one here](https://github.com/join) if needed.

```bash
# Clone the repository
git clone https://github.com/yourusername/weirdlit-database.git
cd weirdlit-database

# Create a new branch
git checkout -b add-book-title

# Create your markdown file
cp book-template.md books/press-name/year-book-title.md

# Edit the file using your preferred markdown editor, then commit
git add books/press-name/year-book-title.md
git commit -m "Add: Book Title by Author"
git push origin add-book-title
```

Then create a Pull Request on GitHub.

---

## 📝 Path 2: For Non-Technical Contributors

**Don't worry about Git, GitHub, or technical stuff!** You can still contribute easily:

### Simple Steps

1. **Download the template or example**: 
   - Use [`book-template.md`](book-template.md) as a starting point, or
   - Use the complete example file [`2001-far-side-lake.md`](2001-far-side-lake.md) as a reference (this shows all fields filled in and represents [this live page](https://www.weirdlit.com/press/ashtree/books/2001-far-side-lake))
2. **Open a text editor**: Use any text editor (see "Markdown Editor Suggestions" above for recommendations, or use Notepad, TextEdit, Word, Google Docs, etc.)
3. **Fill in the information**: Follow the template/example and fill in what you know about the book
4. **Save as a text file**: Save it with a name like `2024-book-title.md` or `2024-book-title.txt`
   - **Remember**: Year at beginning is mandatory, ideally no more than 3 words after the year
5. **Send it to us**: Email your completed file to **sachinwalia2k8@gmail.com**

### What to Include

- The completed markdown/text file with book information
- Images (if you have them) - attach them to the email
- Any notes or questions you have

### We'll Handle the Rest

Once we receive your contribution:
- We'll format it properly if needed
- Add it to the database
- Process and watermark any images you provided
- Credit you as a contributor

**No technical knowledge required!** Just fill out the template and send it to us.

---

## Book Information Format

All book entries use Markdown format with YAML frontmatter. This makes it easy to read and edit, even for non-technical contributors.

### Getting Started

You have two options for creating a new book entry:

1. **Start with the template**: Use [`book-template.md`](book-template.md) - a blank template with all fields and instructions
2. **Start with the example**: Use [`2001-far-side-lake.md`](2001-far-side-lake.md) - a complete, real-world example showing all fields filled in
   - This example represents the live web page: [https://www.weirdlit.com/press/ashtree/books/2001-far-side-lake](https://www.weirdlit.com/press/ashtree/books/2001-far-side-lake)
   - Copy it and modify it with your book's information

### Required Information

- Press name (e.g., "centipede", "ashtree")
- Publication year
- Book title
- Filename (URL-friendly format)

**Filename Guidelines:**
- **Publishing year at the beginning is mandatory** - ensure it is accurate (4 digits, e.g., "2024")
- Format: `{year}-{title-slug}.html` where title-slug is lowercase with hyphens
- **Ideally, use no more than 3 words hyphenated after the year** for better readability
- Examples:
  - ✅ Good: `2001-far-side-lake.html` (3 words after year)
  - ✅ Good: `2024-mowt-metcalfe.html` (abbreviation acceptable)
  - ⚠️ Avoid: `2001-far-side-of-the-lake-and-other-stories.html` (too long)

### Optional but Valuable Information

- Author(s) and editor(s)
- ISBN, format, page count, dimensions, price
- Genres
- **Complete table of contents** - ⚠️ **Especially important!** If you provide high-quality images of the table of contents pages, we use OCR (Optical Character Recognition) and ML (Machine Learning) to automatically extract this data. You don't need to manually type everything—just upload clear images!
- **Bibliography or Story Sources** - ⚠️ **Especially important!** Similar to table of contents, images of bibliography/story sources pages can be automatically extracted using OCR and ML, saving you time from manual typing.
- Edition details (binding, print run, signatures, etc.)
- Description of the book
- Trivia and background information
- Images of the book
- Related titles
- External links to reviews or resources

### External Links of Interest

When contributing external links, consider including the following resources (all optional but valuable):

- **Publisher's page** - Links to the publisher's official page for the book (if available)
  - Example: `https://www.centipedepress.com/book-title.html`
- **ISFDB page for the book or collection** - Links to the Internet Speculative Fiction Database entry for the specific book or collection
  - Example: `https://www.isfdb.org/cgi-bin/pl.cgi?279934`
- **ISFDB page for the author(s), editor(s)** - Links to ISFDB author/editor pages
  - Example: `https://www.isfdb.org/cgi-bin/ea.cgi?692`
- **Goodreads page for the book reviews** - Links to Goodreads where readers can find reviews and ratings
  - Example: `https://www.goodreads.com/book/show/123456`
- **Third party reviews of the same edition** - Links to reviews, articles, or blog posts specifically about this edition
  - Example: Reviews from Locus Magazine, Publishers Weekly, or collector blogs

**Format for external links in your markdown file:**
```markdown
# External Links (Optional)

- [Publisher's Page](https://publisher.com/book-title)
  Official publisher page for this edition
- [ISFDB: Book Title](https://www.isfdb.org/cgi-bin/pl.cgi?123456)
  ISFDB entry for Book Title
- [ISFDB: Author Name](https://www.isfdb.org/cgi-bin/ea.cgi?789)
  ISFDB entry for Author Name
- [Goodreads: Book Title](https://www.goodreads.com/book/show/123456)
  Goodreads page with reviews and ratings
- [Review at Locus Magazine](https://locusmag.com/review)
  Review of this specific edition
```

## Directory Structure

```
weirdlit-database/
├── README.md (this file)
├── CONTRIBUTING.md (detailed contribution guidelines)
├── book-template.md (template for new entries)
├── books/
│   ├── centipede/
│   │   └── 2024-mowt-metcalfe.md
│   ├── ashtree/
│   │   └── 2001-far-side-lake.md
│   └── chiroptera/
└── images/ (images will be organized by press and year)
```

## Presses in the Database

### Currently Included

- **Centipede Press**: Limited edition books, often signed and numbered
- **Ash-Tree Press**: Specialized in ghost stories and supernatural fiction
- **Chiroptera Press**: Coming soon

### Presses We're Looking For

We're actively seeking contributions for books from these presses:

- **Arkham House**: Founded by August Derleth and Donald Wandrei, one of the most important publishers of weird fiction
- **Mount Abraxxas**: Specialized in limited edition weird and horror fiction
- **Ghost Story Press**: Published ghost stories and supernatural fiction
- **Carcosa Press**: Limited edition books focusing on weird fiction
- **Sarob Press**: Specialized in ghost stories and supernatural fiction
- **Zagava**: Limited edition books focusing on weird fiction and literary horror
- **Haunted Library Press**: Specialized in ghost stories and supernatural fiction
- **Swan River Press**: Irish publisher specializing in weird fiction and supernatural literature
- **Fedogan and Bremer**: Limited edition publisher of weird fiction and horror
- **Egaeus Press**: Limited edition publisher of weird fiction and supernatural literature
- **Tartarus Press**: Limited edition publisher specializing in weird fiction, supernatural literature, and ghost stories

We also welcome contributions for books from other small and arcane presses that focus on weird fiction, horror, fantasy, crime, science fiction, and supernatural literature.

## Guidelines

### Accuracy

- Verify all information before submitting
- Include sources when possible (especially for rare or disputed information)
- If you're unsure about something, note it in your submission

### Completeness

- Fill in as many fields as possible, but it's okay to leave optional fields empty
- Better to have partial information than no information
- Others can contribute additional details later

### Images

**Important: Do not upload images directly to GitHub.** GitHub repositories are not designed for large image files. Instead, follow the process below.

#### Image Upload Process

1. **Request access** to our [Google Drive folder](https://drive.google.com/drive/folders/16TDT6FqcwKQr2pN1guJEw2rSe7Zw7HQI?usp=drive_link)
   - You can request access directly through the Google Drive link, or
   - Email us at sachinwalia2k8@gmail.com
   
   **When requesting access, please provide:**
   - Your name
   - Which press you're contributing for (e.g., Centipede Press, Ash-Tree Press, etc.)
   - Which book(s) you plan to contribute images for
   - Your social media account (if possible) - this helps us verify contributors beforehand
   
2. **Upload images** to the respective press folder in Google Drive (once access is granted)
3. **Check for existing files** - Make sure there isn't a file with the same name
4. **If a file exists with the same name**, increment the number from the highest existing number

**Google Drive Folder:** [https://drive.google.com/drive/folders/16TDT6FqcwKQr2pN1guJEw2rSe7Zw7HQI?usp=drive_link](https://drive.google.com/drive/folders/16TDT6FqcwKQr2pN1guJEw2rSe7Zw7HQI?usp=drive_link)

#### Image File Naming Format

Images must follow this naming convention:

```
book-name-without-extn-{running-number}.jpg
```

**Format rules:**
- Use the book's filename (without the `.html` extension) as the base name
- Use lowercase letters and hyphens (no spaces or special characters)
- Add a running number starting from `01`
- Always use `.jpg` extension
- Numbers should be zero-padded (01, 02, 03, not 1, 2, 3)

**Examples:**
- For book `2024-mowt-metcalfe.html`:
  - `2024-mowt-metcalfe-01.jpg` (front cover)
  - `2024-mowt-metcalfe-02.jpg` (title page)
  - `2024-mowt-metcalfe-03.jpg` (table of contents)
  - `2024-mowt-metcalfe-04.jpg` (interior page)

- For book `2001-far-side-lake.html`:
  - `2001-far-side-lake-01.jpg`
  - `2001-far-side-lake-02.jpg`
  - `2001-far-side-lake-03.jpg`

- For book `1995-alabaster-hand.html`:
  - `1995-alabaster-hand-01.jpg`
  - `1995-alabaster-hand-02.jpg`

**Before uploading, check the Google Drive folder:**
- If `2024-mowt-metcalfe-01.jpg` through `2024-mowt-metcalfe-05.jpg` already exist
- Your next image should be `2024-mowt-metcalfe-06.jpg`

#### Image Gallery Order Mapping

**⚠️ IMPORTANT: The order of items in your `image_gallery` list determines which file number gets assigned!**

When you list images in your markdown file's `image_gallery` section, the order matters:
- **First item in the list** = `01.jpg`
- **Second item** = `02.jpg`
- **Third item** = `03.jpg`
- And so on...

**Example:**
If your `image_gallery` list is:
```yaml
image_gallery:
  - Front Cover
  - Title Page
  - Copyright Page
```

Then your uploaded files should be named:
- `book-name-01.jpg` (for Front Cover)
- `book-name-02.jpg` (for Title Page)
- `book-name-03.jpg` (for Copyright Page)

**Note:** The image title you provide will be used for both the display title and the alt text (for accessibility).

**Make sure the order in your markdown file matches the order you want your images displayed!** If you need to change the display order, reorder the items in the `image_gallery` list and rename your image files accordingly.

#### What Images to Upload

When contributing images, please include the following (when available):

**Required Images:**
- **Front Cover** - The book's front cover/dust jacket
- **Title Page** - The title page of the book
- **Copyright Page** - Provides ISBN, publishing information, and copyright details
- **Table of Contents** - ⚠️ **CRITICAL:** All pages of the table of contents (if multiple pages). High-quality images of these pages are especially valuable because we use OCR (Optical Character Recognition) and ML (Machine Learning) to automatically extract the table of contents data. You don't need to manually type everything—just provide clear, well-scanned images and our system will extract the information automatically!
- **Back Cover** - The back cover or back of dust jacket

**Additional Important Images:**
- **Bibliography / Story Sources Page** - ⚠️ **CRITICAL:** All pages showing where stories were first published (if applicable). Like table of contents, these pages are perfect candidates for OCR and ML extraction. High-quality images of bibliography/story sources pages allow us to automatically extract publication information, saving you from manually typing long lists of sources. Just scan clearly and upload!
- **Limitation Page** - If the book has a limitation statement (please whiteout/redact your limitation number in the image for privacy)
- **Slipcase** - If the book comes with a slipcase, include images of it
- **Important Illustrations** - Any striking or significant interior illustrations
- **Archival Covers** - If the book includes reproductions of original/archival covers
- **Other Notable Features** - Any other important aspects of the book worth documenting (special binding details, endpapers, etc.)

**Image Metadata:**
For all images, make sure to provide:
- **Title** - A descriptive title for the image (e.g., "Front Cover", "Table of Contents Page 1", "Limitation Page")
- **Alt Text** - Alternative text description for accessibility (can be the same as title or more descriptive)

**Example:**
- Image: `2024-mowt-metcalfe-01.jpg`
  - Title: "Front Cover"
  - Alt: "Front cover of Masters of the Weird Tale: John Metcalfe showing dust jacket art by Ben Baldwin"

#### Scanning Best Practices

**Please avoid using phone scanning apps** - they often produce inconsistent quality and distorted images.

**Recommended approach:**
- Use a **cheap flatbed scanner** like the **Canon LiDE 120** (or similar) - [Canon LiDE 120 Product Page](https://www.canon.com/support/product/scanners/canoscan-lide-series/canoscan-lide-120.html)
- Scan at **250 DPI** resolution
- Keep image dimensions to **no more than 1000 x 1500 pixels**
- Compress images before submitting using:
  - **Free option**: [ImageOptim](https://imageoptim.com/mac) (Mac) - Free and open source, drag-and-drop interface
  - **Paid option**: [JPEGMini](https://www.jpegmini.com/) - Paid software with free trial
- Save as JPEG format

**Why these specifications?**
- Flatbed scanners provide consistent, distortion-free images
- 250 DPI is sufficient for web display while keeping file sizes manageable
- The size limit ensures fast loading on the website
- Compression reduces file size without noticeable quality loss

**What to scan:**
Refer to the "What Images to Upload" section above for the complete list. The scanning specifications above apply to all images.

If you don't have access to a scanner, you can still submit photos taken with a camera, but scanned images are preferred for best quality.

### Writing Style

- Use factual, third-person voice
- Avoid AI-sounding language or marketing speak
- Focus on what makes the book interesting or significant
- Keep descriptions concise but informative (4-5 sentences per paragraph)

## Review Process

All submissions go through a review process:

1. **Automated checks**: Format validation, required fields
2. **Manual review**: Accuracy check, completeness assessment
3. **Merge**: Once approved, your contribution becomes part of the database

We aim to review submissions within a few days. If there are questions or needed corrections, we'll comment on your Pull Request.

## Code of Conduct

- Be respectful and constructive in discussions
- Provide accurate information to the best of your knowledge
- Give credit where due (if you're using information from another source, mention it)
- Help improve the database for everyone

## Recognition

Contributors are recognized in the project. Your contributions help preserve information about these important books for future collectors and researchers.

## Who is Behind WeirdLit?

WeirdLit is maintained by collectors and bibliophiles who are passionate about preserving detailed information about limited edition books from specialized presses. The project combines:

- **Collector Expertise** - Contributors who own these books and can provide first-hand, accurate details
- **Technical Innovation** - Advanced OCR, ML, and AI technologies to extract and process information from images
- **Community Collaboration** - A growing community of enthusiasts working together to document these important works

### Project Maintainer: Sachin Walia

**Sachin Walia** brings decades of experience building Data, AI, and ML technologies for Fintech, Media, and DevOps companies. His technical expertise spans:

- **Data Engineering & Architecture** - Designing and implementing large-scale data systems and pipelines
- **Machine Learning & AI** - Developing and deploying ML models for production environments
- **Cloud Infrastructure & DevOps** - Building scalable, reliable systems for high-performance applications
- **Text Processing & Extraction** - Specializing in OCR, NLP, and automated data extraction from unstructured sources

Beyond his technical background, Sachin is an avid book collector with a particular passion for small specialty presses, especially **Centipede Press**. This unique combination of deep technical knowledge and genuine collector enthusiasm drives WeirdLit's mission to preserve and document these important bibliographic works using cutting-edge technology.

**Contact:**
- **Email:** sachinwalia2k8@gmail.com
- **GitHub:** [sachinwalia2k8](https://github.com/sachinwalia2k8)

We're always looking for contributors who share our passion for documenting these specialized presses. Whether you can contribute book information, images, technical expertise, or just help spread the word—every contribution helps preserve this important bibliographic information for future generations.

## Questions?

**For Technical Contributors:**
- Check `CONTRIBUTING.md` for detailed guidelines
- Review `book-template.md` for format examples
- Open an issue on GitHub if you have questions

**For Non-Technical Contributors:**
- Review `book-template.md` for format examples (you can view it directly on GitHub)
- Email us at **sachinwalia2k8@gmail.com** with any questions
- Don't worry about getting the format perfect—we can help fix it!

**General Questions:**
- Contact the maintainers at **sachinwalia2k8@gmail.com**
- We're happy to help regardless of your technical background

## License

By contributing to this database, you agree that your contributions will be made available under the same license as the project. Please ensure you have the right to share any information or images you contribute.

## Thank You!

Thank you for helping build this resource. Every contribution, no matter how small, helps preserve information about these important books for the community.

---

**Note**: This is a community-driven project. Information is provided by contributors and may contain errors. Always verify critical information independently when possible.