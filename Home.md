avtuser@avtdev22:/home$ journalctl -u smartline -n 600 --no-pager | grep -iE 'mail|smtp|sending
|Email'
Aug 09 23:05:55 avtdev22 smartline[788]:   FIND_DISTRIBUTOR_EMAIL: 'honeywell-tech+finddistributor-staging@oxd.com',
Aug 09 23:05:55 avtdev22 smartline[788]:   MAIL_FROM_ADDR: 'postmaster@config.honeywellsmartline.com',
Aug 09 23:05:55 avtdev22 smartline[788]:   SUPPORT_EMAIL_BUGS: 'honeywell-tech+bugs-staging@oxd.com',
Aug 09 23:05:55 avtdev22 smartline[788]:   SUPPORT_EMAIL_POSTSALES: 'honeywell-tech+postsales-staging@oxd.com',
Aug 09 23:05:55 avtdev22 smartline[788]:   SUPPORT_EMAIL_PRESALES: 'honeywell-tech+presales-staging@oxd.com',
Aug 09 23:05:55 avtdev22 smartline[788]:   SMTP_HOST: 'smtp.honeywell.com',
Aug 09 23:05:55 avtdev22 smartline[788]:   SMTP_PORT: '587',
Aug 09 23:05:55 avtdev22 smartline[788]:   SMTP_PASSWORD: 'W2%fnSFEXhzaUkhU',
Aug 09 23:05:55 avtdev22 smartline[788]:   SMTP_USER: 'global/sv-bc35-avt-email',
Aug 09 23:05:55 avtdev22 smartline[788]:   SMTP_TLS_SETTING: 'STARTTLS',
Aug 09 23:06:00 avtdev22 smartline[788]:     host: 'smtp.honeywell.com',
Aug 09 23:06:00 avtdev22 smartline[788]:     auth: { user: 'global/sv-bc35-avt-email', pass: 'W2%fnSFEXhzaUkhU' }
Aug 10 05:16:13 avtdev22 smartline[788]:   message: 'SENDING APPLICATION CREATED MESSAGE',
Aug 10 05:16:13 avtdev22 smartline[788]: You can also view and manage all configurations you have created using this e-mail address.
Aug 10 05:16:15 avtdev22 smartline[788]:   message: 'Email not sent: Error: Message failed: 550 5.7.60 SMTP; Client does not have permissions to send as this sender',
Aug 11 17:51:37 avtdev22 smartline[788]:   message: 'SENDING APPLICATION CREATED MESSAGE',
Aug 11 17:51:37 avtdev22 smartline[788]: You can also view and manage all configurations you have created using this e-mail address.
Aug 11 17:51:37 avtdev22 smartline[788]:   message: 'Email not sent: Error: Message failed: 550 5.7.60 SMTP; Client does not have permissions to send as this sender',
Aug 13 08:02:49 avtdev22 smartline[788]:   message: 'Email not set',
Aug 13 14:04:50 avtdev22 smartline[788]:   message: 'SENDING APPLICATION CREATED MESSAGE',
Aug 13 14:04:50 avtdev22 smartline[788]: You can also view and manage all configurations you have created using this e-mail address.
Aug 13 14:04:51 avtdev22 smartline[788]:   message: 'Email not sent: Error: Message failed: 550 5.7.60 SMTP; Client does not have permissions to send as this sender',
avtuser@avtdev22:/home$ ^C
avtuser@avtdev22:/home$ 