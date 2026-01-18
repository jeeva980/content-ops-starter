---
title: Home
slug: /
sections:
  - type: GenericSection
    title:
      text: Incredulous
      color: text-dark
      type: TitleBlock
    subtitle: Premium Natural Skincare
    text: >
      Discover the power of nature with our handcrafted skincare products. Made with
      pure, natural ingredients for radiant, healthy skin. Experience the incredulous
      difference in every application.
    actions:
      - label: Shop Now
        altText: ''
        url: '#products'
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: secondary
        elementId: ''
        type: Button
      - label: Learn More
        altText: ''
        url: '#about'
        showIcon: true
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: ''
        type: Link
    media:
      url: /images/lip-balm.png
      altText: Incredulous Lip Balm
      elementId: ''
      type: ImageBlock
    badge:
      label: Natural Skincare
      color: text-primary
      type: Badge
    elementId: ''
    colors: bg-light-fg-dark
    styles:
      self:
        alignItems: center
        flexDirection: row
        padding:
          - pt-16
          - pl-16
          - pb-16
          - pr-16
  - type: FeaturedItemsSection
    title:
      text: Our Products
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: Handcrafted with love using natural ingredients
    items:
      - type: FeaturedItem
        title: Face Cream
        subtitle: Rs. 1999
        text: >-
          Our premium face cream is enriched with natural ingredients for glowing,
          radiant skin. Ingredients: Aloe Vera Gel, Shea Butter, Beeswax, Saffron,
          Rose Essential Oil, Licorice Root Extract, Rosehip Oil, Vitamin E Oil.
        actions:
          - label: Buy Now
            url: '#contact'
            icon: arrowRight
            iconPosition: right
            style: primary
            type: Button
        elementId: null
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
            justifyContent: flex-start
            textAlign: center
        image:
          type: ImageBlock
          altText: Incredulous Face Cream
          elementId: ''
          url: /images/lip-balm.png
          styles:
            self:
              borderRadius: x-large
      - title: Lip Balm
        subtitle: Rs. 499
        text: >-
          Our nourishing lip balm keeps your lips soft, hydrated and naturally tinted.
          Ingredients: Beetroot Extract, Cocoa Butter, Beeswax, Aloe Vera Extract,
          Rose Essential Oil, Vitamin E Oil.
        image:
          url: /images/face-cream.png
          altText: Incredulous Lip Balm
          elementId: ''
          type: ImageBlock
          styles:
            self:
              borderRadius: x-large
        actions:
          - label: Buy Now
            url: '#contact'
            icon: arrowRight
            iconPosition: right
            style: primary
            type: Button
        colors: bg-light-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: col
            textAlign: center
            justifyContent: flex-start
        type: FeaturedItem
    actions: []
    badge:
      label: Shop
      color: text-primary
      styles:
        self:
          textAlign: center
      type: Badge
    elementId: products
    variant: two-col-grid
    colors: bg-neutral-fg-dark
    styles:
      self:
        padding:
          - pb-16
          - pt-16
          - pl-16
          - pr-16
        justifyContent: center
      subtitle:
        textAlign: center
  - title: Divider
    colors: bg-light-fg-dark
    styles:
      self:
        padding:
          - pt-7
          - pl-7
          - pb-7
          - pr-7
    type: DividerSection
  - type: GenericSection
    title:
      text: Why Choose Incredulous?
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: The natural choice for your skin
    text: |-
      At Incredulous, we believe in the power of nature. Our products are crafted
      with carefully selected natural ingredients that nourish and protect your skin.
      No harsh chemicals, no artificial fragrances - just pure, effective skincare
      that delivers results you can see and feel.
    media:
      url: /images/face-cream.png
      altText: Incredulous Face Cream
      type: ImageBlock
    badge:
      label: About Us
      color: text-primary
      styles:
        self:
          textAlign: center
      type: Badge
    colors: bg-light-fg-dark
    elementId: about
    styles:
      self:
        flexDirection: row-reverse
        justifyContent: center
        alignItems: center
      subtitle:
        textAlign: center
  - type: FeaturedItemsSection
    title:
      text: Key Benefits
      color: text-dark
      styles:
        self:
          textAlign: center
      type: TitleBlock
    subtitle: What makes our products special
    items:
      - type: FeaturedItem
        title: 100% Natural
        subtitle: Pure Ingredients
        text: >-
          All our products are made with natural, ethically sourced ingredients.
          No parabens, sulfates, or artificial chemicals.
        actions: []
        elementId: null
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: row
            justifyContent: center
            textAlign: left
        image:
          type: ImageBlock
          altText: Natural ingredients icon
          elementId: ''
          url: /images/icon1.svg
          styles:
            self:
              borderRadius: x-large
      - title: Handcrafted
        subtitle: Made with Care
        text: >-
          Each product is carefully handcrafted in small batches to ensure
          quality and freshness.
        image:
          url: /images/icon2.svg
          altText: Handcrafted icon
          elementId: ''
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: row
            textAlign: left
            justifyContent: center
        type: FeaturedItem
      - title: Cruelty Free
        subtitle: Never Tested on Animals
        text: >-
          We are committed to ethical practices. Our products are never
          tested on animals.
        image:
          url: /images/icon3.svg
          altText: Cruelty free icon
          elementId: ''
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-8
              - pl-8
              - pb-8
              - pr-8
            borderRadius: x-large
            flexDirection: row
        type: FeaturedItem
    actions: []
    badge:
      label: Why Us
      color: text-primary
      styles:
        self:
          textAlign: center
      type: Badge
    elementId: ''
    variant: three-col-grid
    colors: bg-neutral-fg-dark
    styles:
      self:
        padding:
          - pb-16
          - pt-16
          - pl-16
          - pr-16
        justifyContent: center
      subtitle:
        textAlign: center
  - title: Divider
    colors: bg-light-fg-dark
    styles:
      self:
        padding:
          - pt-7
          - pl-7
          - pb-7
          - pr-7
    type: DividerSection
  - type: CarouselSection
    title: null
    subtitle: What our customers say
    items:
      - title: >-
          "The face cream is absolutely amazing! My skin feels so soft and hydrated.
          The natural ingredients make all the difference."
        tagline: Happy Customer
        subtitle: 'Priya S., Mumbai'
        text: >-
          I've been using the face cream for 2 months now and the results are
          incredible. Highly recommend!
        image:
          url: /images/person-placeholder-light.png
          altText: Priya S.
          styles:
            self:
              borderRadius: full
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-9
              - pb-9
              - pl-9
              - pr-9
            textAlign: left
            borderRadius: large
            flexDirection: row
            justifyContent: center
        type: FeaturedItem
      - title: >-
          "The lip balm is perfect! Natural tint and keeps my lips moisturized all day.
          Love the beetroot extract formula."
        tagline: Verified Purchase
        subtitle: 'Anita R., Delhi'
        text: >-
          Finally found a lip balm that actually works without any chemicals.
          The rose scent is subtle and lovely.
        image:
          url: /images/person-placeholder-light.png
          altText: Anita R.
          styles:
            self:
              borderRadius: full
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-9
              - pb-9
              - pl-9
              - pr-9
            textAlign: left
            borderRadius: large
            flexDirection: row
            justifyContent: center
        type: FeaturedItem
      - title: >-
          "Best natural skincare products I've ever used. The quality of ingredients
          is evident in every use."
        tagline: Loyal Customer
        subtitle: 'Meera K., Bangalore'
        text: >-
          I've tried both the face cream and lip balm. Both are fantastic!
          Will definitely be ordering again.
        image:
          url: /images/person-placeholder-light.png
          altText: Meera K.
          styles:
            self:
              borderRadius: full
          type: ImageBlock
        actions: []
        colors: bg-neutralAlt-fg-dark
        styles:
          self:
            padding:
              - pt-9
              - pb-9
              - pl-9
              - pr-9
            textAlign: left
            borderRadius: large
            flexDirection: row
            justifyContent: center
        type: FeaturedItem
    elementId: null
    variant: next-prev-nav
    colors: bg-light-fg-dark
    styles:
      self:
        justifyContent: center
      subtitle:
        textAlign: center
  - title: Divider
    colors: bg-light-fg-dark
    styles:
      self:
        padding:
          - pt-7
          - pl-7
          - pb-7
          - pr-7
    type: DividerSection
  - title:
      text: Get in Touch
      color: text-dark
      type: TitleBlock
    subtitle: We'd love to hear from you
    text: |-
      Have questions about our products? Want to place an order?
      Fill out the form below and we'll get back to you as soon as possible.
    media:
      fields:
        - name: name
          label: Name
          hideLabel: true
          placeholder: Your name
          isRequired: true
          width: full
          type: TextFormControl
        - name: email
          label: Email
          hideLabel: true
          placeholder: Your email
          isRequired: true
          width: full
          type: EmailFormControl
        - name: message
          label: Message
          hideLabel: true
          placeholder: Your message (include product name and quantity for orders)
          width: full
          type: TextareaFormControl
      elementId: contact-form
      styles:
        self:
          padding:
            - pt-6
            - pb-6
            - pl-6
            - pr-6
          borderColor: border-dark
          borderStyle: solid
          borderWidth: 1
          borderRadius: large
      type: FormBlock
      submitButton:
        type: SubmitButtonFormControl
        label: Send Message
        showIcon: false
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: null
    badge:
      label: Contact Us
      color: text-primary
      type: Badge
    colors: bg-light-fg-dark
    elementId: contact
    type: GenericSection
seo:
  metaTitle: Incredulous - Premium Natural Skincare Products
  metaDescription: Discover Incredulous - handcrafted natural skincare products including Face Cream and Lip Balm made with pure, natural ingredients.
  socialImage: /images/lip-balm.png
  type: Seo
type: PageLayout
---
