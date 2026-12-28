---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/CV_website_20261228.pdf
      headings:
        about: 'Welcome!'
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
        My group and I seek to learn about the character and dynamics of the Earth's tectonic plates. In particular, we are interested in the plate boundaries: rifts, ridges, subduction zones, and -- most of all -- the crucial boundary at the bottom of the plate, the ``LAB'' (Lithosphere-Asthenosphere Boundary) that mediates the relationship between the plates and the planetary interior. 

        We apply a variety of geophysical techniques to investigate the deep inaccessible portions of the planet":" body and surface wave tomography, shear wave splitting, body wave attenuation, receiver functions (both P-s and S-p), among others. My favourite work involves harnessing multiple data types in joint inversions, using disparate observations with complementary sensitivity to address any one data-type's weak spots.

    I think a lot about ``inverse theory'', which includes regression, tomography, machine learning, etc... anything that involves the mathematical relationships between what we can observe and what we want to know. 

        Please reach out if you are interested in joining my group or collaborating 😃
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: collection
    content:
      title: Recent Publications
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
  - block: collection
    id: talks
    content:
      title: Recent & Upcoming Talks
      filters:
        folders:
          - events
    design:
      view: card
  - block: collection
    id: news
    content:
      title: Recent News
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: blog
      # Choose how many pages you would like to display (0 = all pages)
      count: 10
      # Filter on criteria
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
    design:
      # Choose a layout view
      view: card
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]
---
