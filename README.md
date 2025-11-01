# MP3-Tag-Reader-and-Editor
Developed a C-based MP3 Tag Reader &amp; Editor to read and modify ID3v2.3 metadata such as title, artist, album, year, genre, and comments. Implemented binary file parsing, endianness conversion, command-line options, and input validation for reliable metadata viewing and editing. Strengthened understanding of file I/O and tag structures in MP3 format

Here is a clean and professional **README.md** for your MP3 Tag Reader & Editor project:

---

# 🎵 MP3 Tag Reader & Editor (ID3v2.3) – C Project

A command-line based **MP3 Tag Reader & Editor** built using **C language**, capable of reading and modifying ID3v2.3 metadata tags of MP3 files. This project demonstrates binary file handling, endian conversion, and command-line argument processing.

---

## 📌 Features

✅ Reads MP3 metadata (ID3v2.3)
✅ Displays tags:

* Title
* Artist
* Album
* Year
* Genre
* Comment

✅ Edit any tag from the terminal
✅ Validates inputs & provides help menu
✅ Implements big-endian to little-endian conversion
✅ Issues meaningful error messages for wrong usage

---

## 🧠 Learning Objectives

* Working with **binary files in C**
* Understanding **MP3 file structure & ID3v2.3 tags**
* Performing **endianness conversion**
* Using **command-line arguments** for utilities
* Building **modular C programs** with header files

---

## 🛠️ Tech Stack

| Component   | Technology                                      |
| ----------- | ----------------------------------------------- |
| Language    | C                                               |
| File format | MP3 (ID3v2.3 Tag Structure)                     |
| Concepts    | File I/O, Binary Parsing, Structuring CLI tools |

---

## 📂 Project Structure

```
/project
 ├── main.c
 ├── MP3_header.h
 ├── help_validate.c
 ├── view.c
 ├── edit.c
 └── MP3file
```

---

## 🚀 Usage

### 📥 **View MP3 Tags**

```
./a.out -v song.mp3
```

### ✏️ **Edit MP3 Tag**

Syntax:

```
./a.out -e <tag> <new_value> song.mp3
```

Example (change Title):

```
./a.out -e -t "New Song Title" song.mp3
```

### 🆘 **Help**

```
./a.out --help
```

---

## 🏷️ Supported Edit Tag Options

| Option | Tag Edited      |
| ------ | --------------- |
| `-t`   | Title           |
| `-a`   | Artist          |
| `-A`   | Album           |
| `-y`   | Year            |
| `-C`   | Genre / Content |
| `-c`   | Comment         |

---

## 📸 Demo Output

```
------------------------------------------------------------------------
        MP3 Tag Reader and Editor for ID3v2
------------------------------------------------------------------------
Title      :   Song Name
Artist     :   Artist Name
Album      :   Album Name
Year       :   2023
Music      :   Pop
Comment    :   Sample comment
------------------------------------------------------------------------
```

---

## 🧪 Testing Notes

* Works with **ID3v2.3** tags only
* Ensure the MP3 files contain standard ID3 frames (TIT2, TPE1, TALB, TYER, TCON, COMM)

---
