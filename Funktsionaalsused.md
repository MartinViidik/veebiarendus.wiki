# 404 leht
Ise olen ka üllatunud selle funktsionaalsuse töötamises, ma paigaldasin plugini mis käsitleb 404 lehtede kuvamist, aga arvasin, et mu nginxi lisatud koodi jupp overrideb selle, aga lehe kallal töötamise ajal tuli see ette.
![](http://i.imgur.com/msmB1NW.png)

# Contact form

About lehel on olemas contact form 7 pluginiga pandud emaili väli. Selleks, et saada antud funktsionaalsus tööle pidi ka lisaks paigaldama Gmail SMTP nimelise plugini mis seadistas lehte gmaili kasutama.

![](http://i.imgur.com/JTRz2WR.png)
![](http://i.imgur.com/R9MvWma.png)

# Google analytics

![](http://i.imgur.com/HiukQO7.png)

# Dropbox backup

Kasutan plugini "dropbox backup and restore", mida kasutaksin selleks, kui ma tahaks hakata mingeid suuri muudatusi korda saatma enda lehel. Kuna mu lehe sisu ei hakka väga muutuma, siis ei ole tihe ja pidev backupi tegemine vajalik. Esimese backupi tegemine võttis paar minutit, see koosneb 99 arhiveeritud osast ja terve backupi suurus on 155.35mb

# A/B Testimine

Tänu Header ja Footer pluginile Wordpressis oli selle koodi paigaldamine suhteliselt kerge. Lihtsalt kui lisada uus leht lehele, tuleb kindlaks teha, et see tuleb välja jätta testimisest, muidu leht hakkab ümberjuhitama lehtedel millel ta seda tegema ei peaks. 

Lehel käib testimine niimoodi, et kui about lehele minna, siis 100% kasutajatest viiakse üle alternatiivsele (lisaks ka koledamale) versioonile sellest lehest. Lisaks on ka võimalus muuta kui palju % kasutajatest viiakse üle alternatiivile.

# Custom form

Blogile on võimalik lisada custom form, mis laseb kasutajal sisestada antud artikli autori nime. Artikli nime sisestamine käib uue blogi postituse tegemise jooksul, formide juures. 

![](http://i.imgur.com/kcb01Jk.png)

Single.php koodis on sellele pühendatud sektsioon mis paigaldab selle teksti enne blogi sisu alustamist.


`<div class="blog-content <?php echo esc_attr($wrapper); ?>">`
`<?php $credits = get_post_meta($post->ID, 'credits', false); ?>`
`<ul>`
`<?php foreach($credits as $credit) {`
`echo '<li>'.$credit.'</li>';`
`} ?>`
`</ul>`

# XML Sitemap
https://www.martinviidik.com/index.php?xml_sitemap=params=

Genereeritud XML Sitemap Generator pluginiga ja lisaks veel üle testitud google search console testeriga


