 # LINK https://developers.facebook.com/ 
Login your facebook account. 

CLICK!
![Снимок экрана 2023-02-09 в 15 14 12](https://user-images.githubusercontent.com/112162278/217797613-9010c3bf-0210-428a-b4b5-ba7b0a159fbd.png)


**CREATE APP -> CONSUMABLE**
![Снимок экрана 2023-02-09 в 15 16 01](https://user-images.githubusercontent.com/112162278/217797970-d4452fc3-bbca-44a3-a3d0-60ad055c77a8.png)

## # SET UP INSTAGRAM BASIC DISPLAY

REDIRECT URL in 3 field: https://www.elle-pharm.com/instagram/token/redirect 
![Снимок экрана 2023-02-09 в 15 27 55](https://user-images.githubusercontent.com/112162278/217800439-b823b2ff-be5e-4d03-bfbc-c84a0c9b5415.png)



## ADD INSTAGRAM TESTERS
![Снимок экрана 2023-02-09 в 15 21 32](https://user-images.githubusercontent.com/112162278/217799076-ec5f1638-148c-4a80-8778-4cadbfce1f4e.png)
![Снимок экрана 2023-02-09 в 15 20 24](https://user-images.githubusercontent.com/112162278/217799127-1a292f8c-7005-4e17-8a86-007d905ea1ba.png)
**ADD YOUR INSTAGRAM NICKNAME**
 ![Снимок экрана 2023-02-09 в 15 22 41](https://user-images.githubusercontent.com/112162278/217799311-d045f6e0-788a-42d2-9ba9-3f2b8a21683c.png)

## CONTINUE in INSTAGRAM

ACCEPT TESTERS INVITE IN INSTAGRAM SETTING
![Снимок экрана 2023-02-09 в 15 23 08](https://user-images.githubusercontent.com/112162278/217799590-6fba6683-f9ae-48ea-927e-550aab2575c7.png)

ADD YOUR INSTAGRAM BASIC DISPLAY CREDENTIAL IN ODOO:

![Снимок экрана 2023-02-09 в 15 25 58](https://user-images.githubusercontent.com/112162278/217799983-ef8af538-08d7-447c-acf1-e57854805165.png)

![Снимок экрана 2023-02-09 в 15 24 46](https://user-images.githubusercontent.com/112162278/217799918-a2dd1158-bea4-4c4d-af26-2585730669c2.png)


## CLICK AUTHORIZE AND GET TOKEN

ALLOW SHARING
![Снимок экрана 2023-02-09 в 15 26 16](https://user-images.githubusercontent.com/112162278/217800055-26c1f245-873d-4793-b6b6-ce535014ca01.png)

# Result
![Снимок экрана 2023-02-09 в 15 30 57](https://user-images.githubusercontent.com/112162278/217801099-8df0178a-fded-475e-8687-05837b4195c9.png)


CODE PROCESS FOR FRONT DEVELOPER!

ACTIVATE ACTION FOR DOWNLOAND INSTA IMAGES:
![Снимок экрана 2023-05-16 в 15 03 24](https://github.com/ERP-SWISS/docs/assets/112162278/ebbe75c4-7656-4cc8-aa19-55b6c17e64c3)

ADD CODE IN TEMPLATE!


`<t t-set="images" t-value="website.get_insta_images()"/>`
                                        `<t t-foreach="images" t-as="img">`
                                            `<a class="instagram_image_item" target="_blank" t-att-href="website.social_instagram">`
                                               `<span t-field="img.img" t-options="{'widget': 'image', 'resize': '65x65'}"/>`
                                            `</a>`
`</t>`




