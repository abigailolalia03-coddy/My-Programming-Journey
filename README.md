#!/usr/bin/env ruby
# frozen_string_literal: true

require "w3c_validators"

def validator(file)
  extension = File.extname(file)
  if extension == ".html"
    W3CValidators::NuValidator.new
  elsif extension == ".css"
    W3CValidators::CSSValidator.new
  end
end

def validate(file)
  puts "Checking #{file}..."

  path = File.expand_path "../_site/#{file}", __dir__
  results = validator(file).validate_file(path)

  return puts "Valid!" if results.errors.empty?

  results.errors.each { |err| puts err }
  exit 1
end

validate "index.html"
validate File.join "assets", "css", "style.css"

# ⋆𐙚₊˚⊹♡ My-Programming-Journey ᭪༊

# Hi y'all, I'm Abi po! ⸜(｡˃ ᵕ ˂ )⸝♡

𝜗ৎ Welcome to my GitHub profile! ^-^ ⡞⠳⣄⣀⣠⠞⢷ ֹ۪

I'm a BSIT student who is starting my journey in the world of programming and technology. I'm still learning, exploring, and improving my coding skills one step at a time.
⏔⏔⏔ ꒰ ᧔ෆ᧓ ꒱ ⏔⏔⏔

## About Me 𐔌՞. .՞𐦯
- ˚ʚ♡ɞ˚ BSIT Student
- ˚ʚ♡ɞ˚ Beginner Programmer
- ˚ʚ♡ɞ˚ Currently learning Java
- ˚ʚ♡ɞ˚ Exploring programming and software development
- ˚ʚ♡ɞ˚ Goal: Become a skilled IT professional
- ˚ʚ♡ɞ˚ Learning something new every day!
⏔⏔⏔ ꒰ ᧔ෆ᧓ ꒱ ⏔⏔⏔

## My Programming Languages(..◜ᴗ◝..)

- ˚ʚ♡ɞ˚Java (Currently Learning)
- ˚ʚ♡ɞ˚HTML (Planning to Learn)
- ˚ʚ♡ɞ˚CSS (Planning to Learn)
- ˚ʚ♡ɞ˚JavaScript (Planning to Learn)
⏔⏔⏔ ꒰ ᧔ෆ᧓ ꒱ ⏔⏔⏔

## My Goals ᕙ(  •̀ ᗜ •́  )ᕗ
- ˚ʚ♡ɞ˚Improve my programming skills
- ˚ʚ♡ɞ˚Build my first projects
- ˚ʚ♡ɞ˚Learn different programming languages
- ˚ʚ♡ɞ˚Become better at problem-solving
- ˚ʚ♡ɞ˚Create something meaningful through technology
⏔⏔⏔ ꒰ ᧔ෆ᧓ ꒱ ⏔⏔⏔
## ⊹ ︶︶︶  ୨୧  ︶︶︶ ⊹ ︶︶︶  ୨୧  ︶︶︶ ⊹ ︶︶︶  ୨୧  ︶︶︶ ⊹
## My Codingsssss Yeszzzz :3 
- [Midterm lab Task #1](https://nationalueduph-my.sharepoint.com/:u:/r/personal/portugalao_students_nu-clark_edu_ph/Documents/Microsoft%20Teams%20Chat%20Files/TwoDim.java?d=w306323b1ffd64e16850ae2544fa3bb3a&csf=1&web=1&e=lPqJon)
- [Midterm lab Task #2](https://nationalueduph-my.sharepoint.com/:u:/r/personal/portugalao_students_nu-clark_edu_ph/Documents/Microsoft%20Teams%20Chat%20Files/ThreeDim.java?d=wcec62dd175c84f54955c9ccccfb2edff&csf=1&web=1&e=P2cTN5)
- [Midterm lab Task #3](https://nationalueduph-my.sharepoint.com/:u:/r/personal/portugalao_students_nu-clark_edu_ph/Documents/Microsoft%20Teams%20Chat%20Files/StudentGradeMan.java?d=w5e5440ca9da941d7996abf9e9ae60097&csf=1&web=1&e=xrd3eM)
- [Midterm lab Task #4](https://nationalueduph-my.sharepoint.com/:u:/r/personal/portugalao_students_nu-clark_edu_ph/Documents/Microsoft%20Teams%20Chat%20Files/StudentGradeMan%201.java?d=wc97f64d2edc345dfbf5d5fcbf1f98948&csf=1&web=1&e=MKdmgJ)

## My Journey ( ꩜ ᯅ ꩜;)⁭ ⁭

This repository contains my programming activities, exercises, practice codes, and projects as I continue learning.

ᛝ Every line of code is part of my progress!

⊹ ︶︶︶  ୨୧  ︶︶︶ ⊹

 "Every expert was once a beginner hehe."

Thanks for visiting my profile! ♡ ₍₍⚞(˶>ᗜ<˶)⚟⁾⁾\
