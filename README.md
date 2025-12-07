# WeirdLit Database

A crowdsourced database of books from small and arcane presses, focusing on weird fiction, horror, fantasy, crime, science fiction, and supernatural literature. This database captures information about out-of-print presses and provides detailed bibliographic information about some of the best small specialty presses that are creating high-quality works of art.

> **💡 New to Git/GitHub?** No problem! You can contribute by simply filling out our template and emailing it to us. See the "Path 2: For Non-Technical Contributors" section below. We'll handle all the technical stuff for you.

## About This Project

WeirdLit is a comprehensive database that documents books from specialized presses that are often difficult to find information about. We capture information about presses that are no longer active (preserving their legacy) and provide detailed bibliographic information about active specialty presses that continue to create high-quality, limited edition works of art.

This project relies on the knowledge and contributions of collectors, bibliophiles, and enthusiasts who have first-hand experience with these books.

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
- **Both active and inactive presses**—preserving information about presses that are no longer active, and documenting the exceptional work of active specialty presses creating high-quality limited editions
- **Community-driven by collectors** who own these books and can provide first-hand, accurate details

**In essence:** ISFDB tells you *what* was published. WeirdLit tells you *exactly what that specific limited edition looks like, feels like, and contains*—information that's crucial for collectors but often missing from general databases.

Both databases serve important but different purposes, and we encourage using both resources!

## How to Contribute

We welcome contributions from anyone who has information about books from these presses. **You don't need to be technical to contribute!** Choose the path that works best for you:

---

## 🚀 Path 1: For Tech-Savvy Contributors

If you're comfortable with Git, GitHub, and Markdown, you can contribute directly:

### Quick Start

1. **Fork this repository** on GitHub
2. **Copy the template**: Use `book-template.md` as a starting point
3. **Fill in the information** about a book you own or know about
4. **Create a Pull Request** with your contribution
5. **Include images** if you have them (they'll be processed and watermarked)

### Using Git

```bash
# Clone the repository
git clone https://github.com/yourusername/weirdlit-database.git
cd weirdlit-database

# Create a new branch
git checkout -b add-book-title

# Create your markdown file
cp book-template.md books/press-name/year-book-title.md

# Edit the file, then commit
git add books/press-name/year-book-title.md
git commit -m "Add: Book Title by Author"
git push origin add-book-title
```

Then create a Pull Request on GitHub.

---

## 📝 Path 2: For Non-Technical Contributors

**Don't worry about Git, GitHub, or technical stuff!** You can still contribute easily:

### Simple Steps

1. **Download the template**: Click on `book-template.md` in this repository and copy its contents
2. **Open a text editor**: Use any text editor (Notepad, TextEdit, Word, Google Docs, etc.)
3. **Fill in the information**: Follow the template and fill in what you know about the book
4. **Save as a text file**: Save it with a name like `2024-book-title.md` or `2024-book-title.txt`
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

## What You Can Contribute

- **New book entries**: Add information about books not yet in the database
- **Corrections**: Fix errors or add missing information to existing entries
- **Images**: Submit high-quality photos of book covers, interior pages, etc.
- **Additional details**: Expand descriptions, add trivia, or include first publication information

## Book Information Format

All book entries use Markdown format with YAML frontmatter. This makes it easy to read and edit, even for non-technical contributors.

### Required Information

- Press name (e.g., "centipede", "ashtree")
- Publication year
- Book title
- Filename (URL-friendly format)

### Optional but Valuable Information

- Author(s) and editor(s)
- ISBN, format, page count, dimensions, price
- Genres
- Complete table of contents
- Edition details (binding, print run, signatures, etc.)
- Description of the book
- Trivia and background information
- Images of the book
- Related titles
- External links to reviews or resources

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

- High resolution preferred (we'll process them for web)
- Include multiple angles if possible (cover, title page, table of contents, etc.)
- Images will be watermarked to protect your collection

#### Scanning Best Practices

**Please avoid using phone scanning apps** - they often produce inconsistent quality and distorted images.

**Recommended approach:**
- Use a **cheap flatbed scanner** like the **Canon LiDE 120** (or similar)
- Scan at **250 DPI** resolution
- Keep image dimensions to **no more than 1000 x 1500 pixels**
- Compress images using tools like **JPEGMini** before submitting
- Save as JPEG format

**Why these specifications?**
- Flatbed scanners provide consistent, distortion-free images
- 250 DPI is sufficient for web display while keeping file sizes manageable
- The size limit ensures fast loading on the website
- Compression reduces file size without noticeable quality loss

**What to scan:**
- Front cover
- Title page
- Copyright page
- Table of contents
- Any interior illustrations or special pages
- Dust jacket (if applicable)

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
