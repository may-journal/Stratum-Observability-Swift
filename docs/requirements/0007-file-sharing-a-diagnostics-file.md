# 0007 Sharing a diagnostics file

## Why

My app keeps its events in a file on the device, so a person can share that file with me.

## Measurement

published events the file holds as JSON lines with private values left out

-

events published through the file plugin

## Requirements

1. Writes one JSON line per event
   1. GIVEN Developer uses the file plugin with my file
      1. WHEN I publish an event
         1. THEN the file holds one JSON line with its key
2. Hides private values
   1. GIVEN Developer passes a private field
      1. WHEN I publish that private field
         1. THEN the file names the field without its value
3. Rotates at the size cap
   1. GIVEN Developer sets a small size cap
      1. WHEN I publish past the cap
         1. THEN earlier lines move to one older file
