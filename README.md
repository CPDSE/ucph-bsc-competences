# Data-science competences by UCPH BSc courses

Public site: https://cpdse.github.io/ucph-bsc-competences/

A course-by-competence overview of the 21 compulsory courses in the BSc Pharmacy at the University of
Copenhagen: for each course, which sub-areas of CPDSE's data-science competence model it teaches, at which
level (L1–L3), and in how many of the eight categories it assesses something.

The levels are a first reading made by the Center for Pharmaceutical Data Science Education (CPDSE) and are
being checked by the course owners. The evidence behind each level is kept internal to PharmaSchool and CPDSE.

## How this site is made

`index.html` is generated; do not edit it here. It is built in the internal repo
`CPDSE/pharmaschool-analyses` and copied in:

```bash
cd ~/Developer/CPDSE/pharmaschool-analyses
python3 -I products/bsc-course-competences/build.py --public
cp products/bsc-course-competences/out/public/index.html ../ucph-bsc-competences/index.html
cd ../ucph-bsc-competences && git add index.html && git commit -m "Update overview" && git push
```

Corrections: contact CPDSE (https://cpdse.dk).
