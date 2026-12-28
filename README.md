# Illustrated procedure template

Copy Template.tex and quickguide.sty into the same folder. Rename the .tex file for your procedure. Edit the product, guide name and revision date in \GuideSetup. Replace \today with a fixed date for a published revision.

Run pdfLaTeX twice from that folder so page totals and references resolve.

    pdflatex Template.tex
    pdflatex Template.tex

Alternatively run latexmk -pdf Template.tex. The example uses HPC_USB_Update.tex and the update_screenshots folder. The blank starter needs no images.

## Writing a guide

- \GuidePage{Title} starts a new page with the product and guide name. Add one wherever you want a deliberate page break. Check long pages for overflow.
- \GuideWarning{Text} highlights a precaution.
- \GuideStep{Title}{Instructions}{\GuidePhoto{photo_01.jpg}} numbers the step and places the image beside it. Use \GuidePhoto[120bp]{photo_01.jpg} to limit its height. Leave the last argument empty as {} for full-width text.
- \GuidePlaceholder{Photo description} reserves space until you have an image.
- Put \label{check} at the beginning of the instructions and refer to it with step~\ref{check}. See the install step in the example.
- \GuideSection{Troubleshooting} introduces a section. Repeat \GuideIssue{Symptom}{What to do} for each row.
- Change the colors in quickguide.sty or override them after loading the package. Keep the product and guide names short enough to fit the footer.

The example's \dialog command is specific to the supplied 1024 by 600 touchscreen captures. Use \GuidePhoto for other screenshots.
