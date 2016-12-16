# Contact form

About lehel on olemas contact form 7 pluginiga pandud emaili väli. Selleks, et saada antud funktsionaalsus tööle pidi ka lisaks paigaldama Gmail SMTP nimelise plugini mis seadistas lehte gmaili kasutama.

![](http://i.imgur.com/JTRz2WR.png)

# Google analytics

![](http://i.imgur.com/HiukQO7.png)

# Dropbox backup

Kasutan plugini "dropbox backup and restore", mida kasutaksin selleks, kui ma tahaks hakata mingeid suuri muudatusi korda saatma enda lehel. Kuna mu lehe sisu ei hakka väga muutuma, siis ei ole tihe ja pidev backupi tegemine vajalik. Esimese backupi tegemine võttis paar minutit, see koosneb 99 arhiveeritud osast ja terve backupi suurus on 155.35mb

# A/B Testimine

Tänu Header ja Footer pluginile Wordpressis oli selle paigaldamine suhteliselt kerge. Lihtsalt kui lisada uus leht lehele, tuleb kindlaks teha, et see tuleb välja jätta testimisest, muidu leht hakkab ümberjuhitama lehtedel millel ta seda tegema ei peaks. 
Kood on:
`<!-- Google Analytics Content Experiment code -->
<script>function utmx_section(){}function utmx(){}(function(){var
k='132273864-0',d=document,l=d.location,c=d.cookie;
if(l.search.indexOf('utm_expid='+k)>0)return;
function f(n){if(c){var i=c.indexOf(n+'=');if(i>-1){var j=c.
indexOf(';',i);return escape(c.substring(i+n.length+1,j<0?c.
length:j))}}}var x=f('__utmx'),xx=f('__utmxx'),h=l.hash;d.write(
'<sc'+'ript src="'+'http'+(l.protocol=='https:'?'s://ssl':
'://www')+'.google-analytics.com/ga_exp.js?'+'utmxkey='+k+
'&utmx='+(x?x:'')+'&utmxx='+(xx?xx:'')+'&utmxtime='+new Date().
valueOf()+(h?'&utmxhash='+escape(h.substr(1)):'')+
'" type="text/javascript" charset="utf-8"><\/sc'+'ript>')})();
</script><script>utmx('url','A/B');</script>
<!-- End of Google Analytics Content Experiment code -->`

