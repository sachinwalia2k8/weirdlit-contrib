---
# Book Template for WeirdLit Database
# Copy this template and fill in the information for your book submission

# REQUIRED FIELDS
# These fields must be filled in for your submission to be accepted

# PRESS NAME MAPPING
# Use the exact folder name (value) for the press field below:
#   Centipede Press          → "centipede"
#   Ash-Tree Press           → "ashtree"
#   Chiroptera Press         → "chiroptera"
#   Arkham House             → "arkham"
#   Mount Abraxxas           → "abraxxas"
#   Ghost Story Press        → "ghoststory"
#   Carcosa Press            → "carcosa"
#   Sarob Press              → "sarob"
#   Zagava                   → "zagava"
#   Haunted Library Press    → "hauntedlib"
#   Swan River Press         → "swanriver"
#   Fedogan and Bremer       → "fedogan"
#   Egaeus Press             → "egaeus"
#   Tartarus Press           → "tartarus"

press: "centipede"  # Press folder name (use exact folder name from books/ directory)
year: "2024"  # Publication year (4 digits)
book_title: "Book Title Here"  # Full title of the book
filename: "2024-book-title.html"  # URL-friendly filename (year-title.html, lowercase, hyphens)

# METADATA
# Fill in as much information as you have. Leave fields empty if unknown.

authors:
  - name: "Author Name"
    search_url: "/search?q=Author+Name"  # Optional: search URL for author page

isbn: ""  # ISBN-10 or ISBN-13 (if available)
format_type: "Hardcover"  # Hardcover, Paperback, etc.
pages: ""  # e.g., "560pp" or "xi + 285pp"
publish_date: ""  # e.g., "October 2024" or "May 20, 2001"
dimensions: ""  # e.g., "7.5\" × 11\"" or "5.5' x 8.5'"
original_price: ""  # e.g., "US$265" or "C$59.00 / US$45.00 / £28.00"

genres:
  - "Horror"
  - "Weird Fiction"
  # Add more genres as needed

publication_type: "Collection"  # Options: "Collection", "Novel", "Anthology", "Non-Fiction", etc.

# Search URLs (optional - will be auto-generated if left empty)
search_abebooks: ""
search_ebay: ""
search_biblio: ""
search_abaa: ""

# IMAGE GALLERY
# List images that should be displayed in the gallery
# 
# IMPORTANT: Images should NOT be uploaded to GitHub. Upload them to Google Drive instead.
# See README.md for Google Drive access instructions.
#
# ⚠️ CRITICAL: The ORDER of items in this list determines which image file gets assigned!
# - The FIRST item in the list = 01.jpg
# - The SECOND item = 02.jpg
# - The THIRD item = 03.jpg
# - And so on...
#
# Example: If your list is:
#   - Front Cover     → This will be assigned to: book-name-01.jpg
#   - Title Page      → This will be assigned to: book-name-02.jpg
#   - Copyright Page  → This will be assigned to: book-name-03.jpg
#
# So make sure the order in this list matches the order you want your images displayed!
# The title you provide will be used for both the display title and alt text.
#
# Image File Naming Format:
# Use the book's filename (without .html extension) as the base name
# Format: book-name-without-extn-{running-number}.jpg
# - Use lowercase letters and hyphens (no spaces or special characters)
# - Add a running number starting from 01 (zero-padded)
# - Always use .jpg extension
#
# Examples:
# - For filename "2024-mowt-metcalfe.html":
#   - Images: 2024-mowt-metcalfe-01.jpg, 2024-mowt-metcalfe-02.jpg, etc.
# - For filename "2001-far-side-lake.html":
#   - Images: 2001-far-side-lake-01.jpg, 2001-far-side-lake-02.jpg, etc.
#
# Before uploading, check Google Drive for existing files and increment from the highest number.
#
# Leave empty if no images available
image_gallery: []
# Example format (uncomment and modify):
# image_gallery:
#   - Front Cover
#   - Title Page
#   - Table of Contents Page 1
#   - Copyright Page
#   - Back Cover

---

# Description

Write a comprehensive description of the book. This should be factual information about the book, its contents, and significance. Aim for 2-4 paragraphs, 4-5 sentences each.

**Do NOT include:**
- Edition details (binding, page count, price, ISBN) - these go in Edition Details section
- Metadata about who signed it, print run numbers - these go in Edition Details section

**DO include:**
- Information about the author(s)
- Overview of the book's contents
- Historical context or significance
- Notable stories or features
- Critical reception or importance

First paragraph (no indentation - this appears as the opening):

This is the first paragraph of the description. It should provide a general overview of the book, author, or collection. This paragraph appears without indentation on the website.

Second paragraph (indented):

This is the second paragraph. It can provide more detailed information about the contents, themes, or significance of the work. Additional paragraphs will also be indented.

Third paragraph (indented):

Continue with additional paragraphs as needed to fully describe the book. Each paragraph should be substantive and informative.

---

# Edition Details

List the specific details about this edition. Use the following standardized format:

1. **Line 1:** Print run information (number of copies, signed/numbered, who signed it)
   - Example: "Limited to 400 copies, each signed by S. T. Joshi with a facsimile signature by John Metcalfe."

2. **Line 2:** Dust jacket information (illustrator, style, if applicable)
   - Example: "Full color wraparound dustjacket art by Ben Baldwin."

3. **Line 3:** Binding style (board color, lettering, sewn binding, end papers, head/tail bands, ribbon marker, top edge stain)
   - Example: "Slipcase, head and tail bands, ribbon marker."

4. **Line 4:** Illustrations (if there are interior illustrations, list illustrators)
   - Example: "Interior illustrations by Rainer Kalwitz."

5. **Line 5:** Old covers, photos, or additional materials (if applicable)
   - Example: "Includes reproductions of original cover art."

6. **Line 6:** Typography information (font, paper type, printing style)
   - Example: "Printed on acid-free paper, offset printing."

7. **Line 7:** Bindery information (which bindery bound the copy, with HTML link if possible)
   - Example: "Bound by [Bindery Name](http://example.com/bindery)."

**Note:** Not all details will be available for every book. Include only what you know. Each detail should be on a separate line.

---

# Table of Contents

⚠️ **IMPORTANT:** If you have high-quality images of the table of contents pages, you don't need to manually type everything! We use OCR (Optical Character Recognition) and ML (Machine Learning) to automatically extract table of contents data from clear images. Just upload well-scanned images of the TOC pages and our system will extract the information for you.

If you prefer to type it manually or want to add it yourself, use the format below:

List the contents of the book. Use the following format:

## For Collections with Sections:

- **Introduction** by Editor Name
- **Section Name** (use this format for section headers)
  - Story Title 1
  - Story Title 2
  - Story Title 3
- **Another Section Name**
  - Story Title 4
  - Story Title 5

## For Simple Collections (no sections):

- Story Title 1
- Story Title 2
- Story Title 3

## For Stories with Authors (Anthologies):

- **Story Title 1** by Author Name
- **Story Title 2** by Author Name

## For Stories with First Published Information:

- Story Title
  - First published: *Publication Name*, Date

## Example:

- **Introduction** by S. T. Joshi
- **The Smoking Leg and Other Stories**
  - The Smoking Leg
  - Picnic
  - Nightmare Jack
- **Judas and Other Stories**
  - Judas
  - Mortmain
- **Uncollected Stories**
  - The Crimson Dragon
  - Brenner's Boy

---

# Trivia (Optional)

Add interesting facts, quotes, or background information about the book. Use the following format:

## Paragraphs:

Write paragraphs of text that provide context or background information.

## Quotes:

> This is a blockquote. Use it for quotes from authors, editors, reviewers, or other sources.
> 
> — Attribution Name, Date

Example:

John Metcalfe's collection is more than a decade in making. The book came out in November 2024. However, editor S. T. Joshi became interested in compiling Metcalfe more than a decade ago as he mentioned in his blog on June 18, 2010:

> I have become interested in the work of the British horror writer John Metcalfe, and may decide to assemble a comprehensive volume of his weird tales.
> 
> — S. T. Joshi, June 18, 2010

---

# Related Titles (Optional)

List related books from the same press or series. Use this format:

- [Related Book Title](relative/path/to/book.html)

Example:

- [Another Book Title](../centipede/books/2023-another-book.html)

---

# External Links (Optional)

Add links to external resources, reviews, or related content. Consider including:

- **ISFDB page for the book or collection** - Internet Speculative Fiction Database entry
- **ISFDB page for the author(s), editor(s)** - ISFDB author/editor pages
- **Goodreads page for the book reviews** - Goodreads page with reviews and ratings
- **Publisher's page** - Official publisher page for this edition
- **Third party reviews of the same edition** - Reviews from magazines, blogs, or other sources

Example:

- [ISFDB: Book Title](https://www.isfdb.org/cgi-bin/pl.cgi?123456)
  ISFDB entry for Book Title
- [ISFDB: Author Name](https://www.isfdb.org/cgi-bin/ea.cgi?789)
  ISFDB entry for Author Name
- [Goodreads: Book Title](https://www.goodreads.com/book/show/123456)
  Goodreads page with reviews and ratings
- [Publisher's Page](https://publisher.com/book-title)
  Official publisher page for this edition
- [Review at Locus Magazine](https://locusmag.com/review)
  Review of this specific edition

---

# Notes for Contributors

1. **Filename Convention:** 
   - Format: `{year}-{title-slug}.html` where title-slug is lowercase with hyphens
   - **Publishing year at the beginning is mandatory** - ensure it is accurate (4 digits)
   - **Ideally, use no more than 3 words hyphenated after the year** for better readability
   - Examples:
     - ✅ Good: `2001-far-side-lake.html` (3 words after year)
     - ✅ Good: `2024-mowt-metcalfe.html` (abbreviation acceptable)
     - ⚠️ Avoid: `2001-far-side-of-the-lake-and-other-stories.html` (too long)

2. **Image Naming and Upload:**
   - **Do NOT upload images to GitHub** - Upload to Google Drive instead (see README.md for access)
   - **File naming format:** `book-name-without-extn-{running-number}.jpg`
   - Use the book's filename (without `.html`) as the base name
   - Use lowercase, hyphens, zero-padded numbers (01, 02, 03, etc.)
   - Examples:
     - For `2024-mowt-metcalfe.html`: `2024-mowt-metcalfe-01.jpg`, `2024-mowt-metcalfe-02.jpg`
     - For `2001-far-side-lake.html`: `2001-far-side-lake-01.jpg`, `2001-far-side-lake-02.jpg`
   - Check Google Drive for existing files and increment from the highest number
   - Images should be high quality (we'll process them for web)
   - Include title and alt text for each image in the image_gallery section

3. **Accuracy:** Please verify all information before submitting. Include sources when possible.

4. **Completeness:** Fill in as many fields as possible, but it's okay to leave optional fields empty.

5. **Formatting:** 
   - Use proper markdown formatting
   - Keep paragraphs concise (4-5 sentences)
   - Use blockquotes for quotes
   - Use lists for contents and other structured data

6. **Table of Contents and Bibliography/Story Sources:** 
   - ⚠️ **CRITICAL:** High-quality images of table of contents and bibliography/story sources pages are especially valuable!
   - We use OCR (Optical Character Recognition) and ML (Machine Learning) to automatically extract this data from clear images
   - You don't need to manually type long lists—just provide well-scanned images and our system will extract the information automatically
   - If you prefer to type it manually or want to add it yourself, that's fine too—use the format shown in the Table of Contents section above

---

# Submission Instructions

1. Copy this template file
2. Rename it to match your book: `{year}-{title-slug}.md`
3. Fill in all required fields and as many optional fields as possible
4. Create a pull request on GitHub with your new or updated markdown file
5. **Images:** Upload images to Google Drive (not GitHub) - see README.md for access and naming instructions

Thank you for contributing to the WeirdLit database!
