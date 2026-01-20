# Overview
Wedding website for Catrin and Richard Pisarski

## tech stack
- astro js
    - `npm create astro@latest`
- tailwindcss
- typescript

Please create a new astro project with the following settings:
- project name: wedding
- project directory: /src
- project type: static
- project language: typescript
- project framework: astro
- project template: blank
- project version: latest

## Section Components
- Header
- Footer
- Hero
- Wedding Details
- Gallery
- RSVP
- FAQs

### Element Components
- Spacer
- Button (primary / secondary)
- Text Button (primary / secondary)

## Pages
- Home
- RSVP

### Home Page
- Header
- Footer
- Hero
- Wedding Details
- Gallery
- RSVP
- FAQs

### RSVP Page
- Header
- Footer
- RSVP Form
- Success Message

## Styles
- Colors
    - Emerald
    - Gold
    - Black

- Typography (google fonts)
    - Bodoni Moda SC (headline) - Regular / 400
    - body (Slabo 27px) - Regular / 400

- Typography Sizes
    - use clamp so it scales with screen size
    - use best practices for typography sizes
        - my preference would be more on the larger than smaller side
    - use stadnard rem for font size


## HTML Structure of components
```html
<section class="bg-{color}">
    <div class="global-padding">
        <Spacer size="base"/>
        <div class="container">
            {content}
        </div>
        <Spacer size="base"/>
    </div>
</section>
```

.global-padding should be 2rem on left and right

## Images
- attempt to use placeholder images related to weddings

## Content
- create a location to wedding details for the website. This should be in a json file. This will allow for easy updates to the content without having to modify the code.

## Animation
- animation is preferred. I would use what is considered the easiest to configure for an astro proejcts. We would be using basic fade and slide animations.


