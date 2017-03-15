## Template Helpers

### attach
FileService üzerinden belirtilen dosyayı template **attachment** olarak ekler. Dönen değer söz konusu dosyanın `cid` değeridir
```
// girdi
<img src="{{attach '/klasör/dosya.jpg'}}" />

// çıktı
<img src="cid:dosya_jpg" />
```

### link
FileService üzerinden belirtilen dosyayı server içinde cache klasörüne indirir. Dönen değer söz konusu dosyanın url adresidir.
```
// girdi
<img src="{{link '/klasör/dosya.jpg'}}" />

// çıktı
<img src="http://sunucum.com/s/klasör/dosya.jpg" />
```

### date
Belirtilen format değerine karşılık bügünün tarihini döndürür. Format için moment.js dökümanına [bakabilirsiniz](https://momentjs.com/docs/#/displaying/).
```
// girdi
{{date 'YYYY'}}

// çıktı
2018
```

### embed
FileService üzerinden belirtilen dosyayının içeriğini alıp yazar. Burada HTML içerik için `{{{}}}` kullanılması gereklidir. Aksi halde Entity encode edilecektir

#### /klasör/dosya.tpl içeriği
```
<div class="pm_logo">Hello World</div>
```
```
// girdi
{{embed '/klasör/dosya.tpl'}}

// çıktı
&#x3C;div class=&#x22;pm_logo&#x22;&#x3E;Hello World&#x3C;/div&#x3E;

// girdi
{{{embed '/klasör/dosya.tpl'}}}

// çıktı
<div class="pm_logo">Hello World</div>
```

### render
FileService üzerinden belirtilen dosyayının içeriğini alıp **render işleminden sonra** yazar. Burada HTML içerik için `{{{}}}` kullanılması gereklidir. Aksi halde Entity encode edilecektir

#### /klasör/dosya.tpl içeriği
```
<div class="pm_logo"><img src="{{attach '/logo.jpg'}}" /></div>
```
```
// girdi
{{render '/klasör/dosya.tpl'}}

// çıktı
&#x3C;div class=&#x22;pm_logo&#x22;&#x3E;&#x3C;img src=&#x22;cid:logo_jpg&#x22; /&#x3E;&#x3C;/div&#x3E;

// girdi
{{{render '/klasör/dosya.tpl'}}}

// çıktı
<div class="pm_logo"><img src="cid:logo_jpg" /></div>
```

### user_variable
Belirtilen key değerine göre tanımlı kullanıcı parametresini döner.
```
// girdi
{{user_variable 'dahili'}}

// çıktı
122
```