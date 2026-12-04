# WIDU.africa Landing Page Prototype

## Purpose

This project is a standalone HTML/CSS/JavaScript prototype for a WIDU.africa landing page. It is not a Drupal module or a production integration with the live WIDU.africa site.

## Drupal 10 compatibility

The page can be integrated with Drupal 10, but it should not be pasted as a complete document into a Drupal page body. It currently includes its own `<!doctype>`, `<html>`, `<head>`, and `<body>`, as well as inline CSS and JavaScript. Drupal provides the document shell, and its text formats may remove or restrict inline styles and scripts.

A Drupal implementation should:

- Convert the page markup into a Twig template or a custom block.
- Put the CSS and JavaScript in separate files and register them through the custom theme or module’s `*.libraries.yml` file.
- Attach the library to the Twig template.
- Put images and fonts in the theme or module’s asset directories and use paths that resolve correctly there.
- Scope styles under a wrapper such as `.widu-landing` to avoid changing the existing Drupal theme’s global styles.
- Reuse the live site’s header, navigation, and footer rather than rendering duplicate site-wide elements.

## Integration with the current WIDU.africa site

The public site serves theme assets from `/themes/custom/dop_base/`, which suggests it uses a custom Drupal theme. This does not confirm the Drupal version or the site’s internal development conventions. Before implementation, confirm the active Drupal version, theme/subtheme strategy, and deployment process with the WIDU website maintainers.

The prototype uses WIDU branding and links to WIDU pages, but it is not yet a visual or technical integration with the live theme. Review its colors, typography, spacing, responsive behavior, accessibility, navigation, and consent requirements against the current site before release.

## Functionality and technical limitations

- The application selector uses client-side JavaScript and redirects visitors to WIDU application URLs. It does not submit an application to Drupal or store form data.
- The “Anna” chatbot uses preset responses in the browser. It does not connect to an AI service or WIDU support.
- WIDU routes, country information, grant details, and Local Calls messaging are hard-coded. Verify the routes and content before launch, and establish who will update time-sensitive information.
- Embedded third-party content may require integration with the site’s consent and privacy controls.
- Review font and image licenses before deploying the assets publicly.

## Suggested integration checklist

1. Confirm Drupal version, active theme, and staging/release process with the WIDU site team.
2. Build the landing page in a custom subtheme or approved custom module; do not modify Drupal core or contributed modules.
3. Convert the document into Drupal-managed markup and preserve the site’s existing global header and footer.
4. Register and attach the CSS and JavaScript as Drupal libraries.
5. Update all asset paths and internal links for the Drupal deployment.
6. Verify all content and application routes with WIDU’s current official information.
7. Test responsive layouts, keyboard navigation, screen readers, consent behavior, and Drupal caching on a staging site before publishing.
