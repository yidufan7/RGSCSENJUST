---
# Leave the homepage title empty to use the site title
title:
date: 2026-12-01
type: landing

sections:
  - block: hero
    content:
      title: |
        网络信息内容安全 
        课题组
      image:
        filename: welcome3.jpeg
      text: |
        <br>
        
        由**张鹏教授**领导的南京理工大学网络空间安全学院网络信息内容安全课题组，围绕**信息内容与社会公共安全**，研究从海量网络信息中对特定安全主题进行自动获取、识别与分析的理论与方法。
  
  - block: collection
    content:
      title: 最新动态
      subtitle:
      text:
      count: 5
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: post
    design:
      view: card
      columns: '1'
  
  - block: markdown
    content:
      title:
      subtitle: ''
      text:
    design:
      columns: '1'
      background:
        image: 
          filename: about.jpg
          filters:
            brightness: 1
          parallax: false
          position: center
          size: cover
          text_color_light: true
      spacing:
        padding: ['20px', '0', '20px', '0']
      css_class: fullscreen

  - block: collection
    content:
      title: 最新发表
      text: ""
      count: 5
      filters:
        folders:
          - publication
        publication_type: 'article'
    design:
      view: citation
      columns: '1'

  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./people/" cta_text="认识团队 →" %}}
    design:
      columns: '1'
---
