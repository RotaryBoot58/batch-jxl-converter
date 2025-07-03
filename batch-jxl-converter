#!/usr/bin/env python3

import sys
import os
import filetype
from pathlib import PosixPath

# Argument parser
arguments = len(sys.argv)

if arguments > 2:
    exit('Too many arguments')
elif arguments < 2:
    exit('Missing arguments')

# Directory validation
directory = PosixPath(sys.argv[1])

if not directory.is_dir:
    exit('The path is not a directory')

# Actual work
original_files_path = directory / 'original_files'

if not original_files_path.exists():
    os.mkdir(original_files_path)

files = []
accepted_formats = [
        'image/png', 
        'image/jpeg', 
        'image/x-portable-pixmap', 
        'image/x-portable-anymap', 
        'image/x-portable-floatmap', 
        'image/x-portable-arbitrarymap',
        'image/x-portable-graymap', 
        'image/apng',
        'image/gif',
        'image/vnd.openexr'
]

for file in directory.iterdir():
    if file.is_file():
        files.append(file)

for file in files:
    file_mime = filetype.guess_mime(file)
    
    if file_mime == None:
        continue

    if file_mime in accepted_formats:
        command = str.format('cjxl --quiet {} {}/{}.jxl', file, file.parent, file.stem)
        os.system(command)

    original_files_destination = str.format('{}/original_files/{}', file.parent, file.name)
    os.rename(file, original_files_destination)
