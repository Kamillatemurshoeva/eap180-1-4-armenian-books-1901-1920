# Armenian Books: 1901–1920 — EAP180/1/4

Scraper and structured metadata dataset for the Armenian Books: 1901–1920 collection from the British Library Endangered Archives Programme, part of Open Data Armenia.

## About

This repository is part of **Open Data Armenia**, an initiative focused on collecting, structuring, and publishing open metadata about Armenian heritage collections around the world.

## Source

- Collection: Armenian Books: 1901–1920
- ID: EAP180/1/4
- Years: 1901–1920
- URL: https://eap.bl.uk/collection/EAP180-1-4/search

## Output

- eap180_1_4_clean.csv
- eap180_1_4_clean.jsonl

## Columns

- item_title
- item_url
- reference
- creation_date
- related_people

## Notes

Some fields were not kept as separate columns because they are constant or not analytically useful for this dataset.

language: Armenian  
script: Armenian  
material: paper  

## Run

pip install -r requirements.txt  
python main.py  

## Rights

All rights belong to their respective owners.
This repository is part of Open Data Armenia and does not claim ownership over the original content.
