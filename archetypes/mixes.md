---
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
date: '{{ .Date }}'
draft: true
duration: ''
genres: []
tags: []
mixcloud: your-user/{{ .File.ContentBaseName }}
tracklist:
  - { time: "00:00", artist: "", title: "" }
---
