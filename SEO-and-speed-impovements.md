1. Disable unused CSS or JS fiels in the __manifest__.py
 - For ex. these files are not used on elle-pharm [
('include', 'web.pdf_js_lib'),
'theme_elle_pharm/static/src/js/drag_upload.js'
]

2. Load Frontend CSS in the bottom of the website and add Page loading to prevent crashed html view.
3. Load Mega menu using ajax request on hover/click
4. Load Products on shop pages using ajax and after the page load
5. Load Categories on shop pages using ajax and after the page load
6. Load Odoo fonts with font-display: swap; attribute
7. Configure CloudFlare