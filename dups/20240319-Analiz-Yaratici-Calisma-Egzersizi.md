tags:: cllb
date:: 20240319

# 20240319-Analiz-Yaratici-Calisma-Egzersizi
.
- [[f/ndx]]
	- rfr: video: 20240319-Analiz-Yaratici-Calisma-Egzersizi.mp4
	- rfr: pprv: [[20240318-Analiz-Yaratici-Calisma-Egzersizi]]
	- rfr: [[20240319-niyi5-Fonksiyonalite-Listesi]]
.
# f/pnt
.
- En son, fonksiyonalite listesini hiyerarşik bir yapı haline getirmede kalmıştık:
	- rfr: [[20240318-niyi5-Fonksiyonalite-Listesi]]
	- Bugün hiyerarşiyi oluşturmaya devam edelim: [[20240319-niyi5-Fonksiyonalite-Listesi]]
- Hiyerarşiyi bayağı genişlettik. Şimdi ne yapacağız?
	- Not: Problem çözerken, kaybolmamak işten değildir.
	  id:: f7a83905-e2c8-470a-9c89-a2c287972166
		- Bunun sebebi şu: 
		- Problem çözmeyi, bir tarlada su kuyusu aramaya benzetebiliriz.
			- Bir tarlamız olduğunu düşünelim.
			- Tarlanın neresinden su çıkar bilmiyoruz.
			- Bir yerde kazmaya başlıyoruz. Kazdıkça derinleşiyoruz. Buradan su çıkabilir veya çıkmayabilir.
			- Sonra başka bir yerden kazmaya başlıyoruz. Orada derinleşiyoruz.
			- Böyle böyle bir sürü derinlemesine kazılar yapıyoruz.
			- Her seferinde bir kazıya başlayınca, diğer kazılarda neler yaptığımızı unutuyoruz. 
			- Çünkü belleğimizin kapasitesi sınırlıdır.
			- Dolayısıyla, bir kuyu kazarken, ara ara durup, en niye burada kuyu kazıyorum? Daha önceki kuyularımdan mı devam etmeliyim? Yoksa başka bir kuyuya mı başlamalıyım? Bunları sormamız lazım.
		- Her bir kuyuya girince, diğer kuyuları unutuyoruz.
		- Bu da sık sık yolumuzu kaybetmemize neden olur.
		- Dolayısıyla şöyle bir şey yapmalıyız:
			- Kuyu kazarken, neler yaptığımızı, nasıl kazı yaptığımızı, neden kazdığımızı bir yere not etmeliyiz.
			- Başka bir deyişle, yolda giderken, nerelerden geçtik, hangi kavşaklardan nereye döndük, neden yaptıkbunu, bu gibi kaptanın seyir defterini kaydetmeliyiz.
	- Önce geçmiş seyrüseferimize (navigasyonumuza) bakacağız.
	  id:: eaa73c41-067b-4099-8904-f07afa2320d6
		- Yani biz bu probleme nereden gelmişiz.
		- Problemler de, bizim gereksinim ağacımız bir ağaç şeklindedir.
		- Bir ağacın gövdesi, dalları, daha ince dalları gibi giderek incelen dallara bir problem üzerinde yaptığımız çözüm çalışmaları.
			- Bu çözüm çalışmalarına şimdilik problem seyrüseferi diyelim.
		- Nerede kalmıştık? Nereden devam etmeliyiz? Onu bulacağız.
	- Biz buraya şuradan gelmiştik:
		- Uygulamayla ilgili fikirler || ((ac027849-cc6a-4bc5-bee5-3dbda7aef09e))
			- Uygulamayla ilgili fikirlere ise, elimizdeki 5-6 problemden çıkarak ulaşmıştık:
			- Elimizdeki problemler || ((5cf05916-e720-4e7f-ad3e-17bebae419f5))
		- Buradan a06 olan, yaklaşımı tercih etmiştik:
		- a06: Problem hikayesini (konusunu) tasvir ederek başlayabiliriz. Problem resmini çıkartıp, onun detaylarına odaklanabiliriz. || ((af731de1-c5c3-4ba8-af6e-9685186bfc3c))
		- Buradan da bütün gereksinimleri hiyerarşik bir liste haline getirmeye gitmiştik:
		- a03: Bütünü ortaya çıkaran hiyerarşik bir fonksiyonalite listesi çıkartalım. || ((0a52c739-6c04-451d-829f-daac8b71cf17))
	- Şimdi ne yapabiliriz?
		- Problem hikayesini tasvir edelim || ((9b5f46c3-8906-4ed2-9f0f-8dfdb1a2c218))
			- a01: Kullanım senaryolarını detaylandıralım ve zenginleştirelim. || ((0db6ec70-f103-492a-87c7-d0e4ce3e33dd))
			- a02: Figma ekranlarını zenginleştirelim. || ((bb0d6338-f421-4302-9d87-fbe5732fe0b9))
		- Problem hikayesini tasvir etmek için, yukarıdaki yaklaşımları uygulayabiliriz.
		- Not: Geçmiş seyrüsefer kayıtlarını incelerken, yeni alternatifler de üretebiliriz.
			- Geçmişte yukarıdaki problemle ilgili 3 alternatif üretmişiz. Ama şimdi istersek, yeni alternatifler de üretebiliriz, elimizdeki yeni tecrübeyi de dikkate alarak.
		- Yeni alternatifler çıkartalım önce bu problemle (Problem hikayesini tasvir etme) ilgili:
		  id:: 968e17c8-f01f-4bd9-8c66-ffc488310f4f
			pprv:: Problem hikayesini tasvir edelim || ((9b5f46c3-8906-4ed2-9f0f-8dfdb1a2c218))
			- a01: Kullanım senaryolarını detaylandıralım ve zenginleştirelim. || ((0db6ec70-f103-492a-87c7-d0e4ce3e33dd))
			- a02: Figma ekranlarını zenginleştirelim. || ((bb0d6338-f421-4302-9d87-fbe5732fe0b9))
			- a03: Bütünü ortaya çıkaran hiyerarşik bir fonksiyonalite listesi çıkartalım. || ((0a52c739-6c04-451d-829f-daac8b71cf17))
			- a04: Yeni çıkardığımız gereksinimlerin mockup tasarımlarını yapalım.
				- Zaten bunu yapınca, Figma ekranları otomatikman zenginleşmiş olur.
				- Mockup çizimlerini yaparken, muhtemelen yeni gereksinimler de keşfederiz.
			- a05: Gereksinim listesini detaylandırabiliriz.
				- Bunu detaylandırırken de, kullanım senaryosunu detaylandırmak için bir kaynak oluşturmuş oluruz.
	- TODO #p/beyza: Bu problem hikayesini tasvir etmeye sen devam edersin. Ben senin çalışmalarını gözden geçiririm, biraz ilerlediğinde. 
		- rfr: Bunları yaparken, olabildiğince kendi adına soru üretmeye çalış. || ((b0c505fb-ea59-4d18-b1bf-61fbf2e5bd13))
		- Biz de bu arada şimdi baştaki problemlere tekrar geri dönelim.
- Elimizdeki problemler || ((5cf05916-e720-4e7f-ad3e-17bebae419f5))
	- Figma ile ilgili sorular çıkartmak +
	- Kategori soruları listesi oluşturmak
	- Kullanıcı deneyimi ile ilgili varyantlar üretmek
	- Uygulamanın dashboard tarafıyla ilgili yeni fikirler üretmek
	- Uygulamayla ilgili yeni ihtiyaç fikirleri geliştirmek
	- Topluluk oluşturmak için içerik fikirleri üretmek
- Uygulamayla ilgili fikirler üretelim
	- Şimdi gereksinimlerin bir kısmı, dokümantasyon niteliğinde.
		- Yani biz bir şey yapacağız. Onu yazıya ve resme döküyoruz. Böylece başka insanlara da düzgün anlatabiliyoruz.
		- Bu güzel bir şey, ama bir yandan da bu biraz yenilikçilikten insanı uzaklaştırabilir.
		- Çünkü dokümantasyon yaparak, aslında zihnimizi daha farklı problemleri karşılayacak çözümler üretmektense, işin detaylı ve doğru spesifikasyonlarının yapılmasına odaklanıyoruz.
	- RDB'ye gereksinimleri koymak. Bunların Figma'da çizilmesi. Use case senaryolarının yazılması.
		- Bu gibi çalışmalar, tasvir ve spesifikasyon türünde çalışmalar.
	- Buna bir ara verelim, şu an birlikte çalışırken.
	- Kullanıcının biz başka hangi ihtiyaçlarını karşılayabiliriz?
		- Bu soruya yanıt arayacak şekilde fikir üretelim.
		- Yeni ihtiyaç fikirleri üretme diyelim buna da.
- Uygulamayla ilgili yeni ihtiyaç fikirleri geliştirmek 20240319
  id:: 968ab2db-a60e-47ae-a10f-c0b6f070adc7
	pprv: Uygulamayla ilgili yeni ihtiyaç fikirleri geliştirmek 20240318 || ((ac027849-cc6a-4bc5-bee5-3dbda7aef09e))
	- Dünden farklı olarak, elimizde bir hiyerarşik gereksinim listesi var.
	- Dolayısıyla daha önce koyduğumuz 6 alternatif yaklaşıma yenilerini ekleyebiliriz:
	- a07: Hiyerarşik gereksinim ağacını gözden geçirelim. Yeni ihtiyaç maddelerini nerelere koyabiliriz? Bunu araştıralım.
	  id:: 448065eb-577f-4090-bfac-751968b87b85
- Gereksinim ağacını kullanarak, yeni ihtiyaç fikirleri üretelim
  id:: 1d1b9e2f-5f30-4ebf-8320-73144e614a63
	- Not: İlk adımda ne yapmalıyız? Zihnimizi ısıtmalıyız.
	  id:: 56622fd7-8bec-4d36-9198-e8f2ba15f174
		- Zihnimizi yeni probleme alıştırmalı ve ısıtmalıyız.
		- Problem tasvirini zihnimizin önüne koyacağız.
		- Problem tasviri, her problemde farklı türden olur.
		- Bazı yerlerde problem tasviri, bir ekran görüntüsü olur.
		- Bazı yerlerde bir hikaye olur.
		- Burada gereksinim ağacının kendisi, problem tasviri.
		- Dolayısıyla gereksinim ağacını gözümüzün önüne koymamız gerekiyor.
	- Mevcut gereksinim ağacı:
		- Problem tasviri: Taslak fonksiyonalite ağacı v03 || ((39ca6c55-b601-4401-b999-6e67aa8243ef))
		- Not: Zihnimizi probleme alıştırmak için, kağıt kalem kullanmak veya daha önce yazdığımız şeyleri tekrar yazmak da iyi olur.
		- Zihni alıştırma:
			- Arama yapma
			- Kayıtlı objelerin navigasyonu
			- Soru detaylarını inceleme
		- Bunlar bildiğimiz gereksinimler.
			- Biz yeni bir şey bulmalıyız.
			- Arama yaparken nerede yenilik yapabiliriz?
			- Arama dışında nerede yenilik yaparız?
			- Not: Kendimize sorular soracağız. Kendi kendine soru sormak da zihni alıştırır.
			- Not: Ben birçok zaman kendi kendime yaptığım düşünmeleri, yazarak yaparım.
			- Not: Kendi kendime düşünürken de yine farklı perspektiflere girmeye çalışırım. 
				- Hep aynı soruyu sormam.
				- Başka nasıl sorabilirim, kendi kendimi yönlendiririm.
			- Kullanıcı niçin arama yapar?
			- Not: Her zaman neden sorusunu sorma alışkanlığımız olsun.
				- Her şeyin nedenini sorgulamalıyız.
			- Kullanıcı niçin arama yapar?
			  id:: 2adf6016-df25-4009-a3bd-4c61e7b6af8a
				- Not: Bu soruyu kendi zihnimde yanıtlamaya başlarım.
					- Kendimi kullanıcının yerine koyarım.
					- Baştan hikayeyi canlandırırım.
					- Diyelim ki, Çeşme'ye tatile gittim. Tatil deneyimimi paylaşmak istiyorum.
					- Merak ediyorum, acaba Niyi5'te tatille ilgili bir Nnn var mı?
					- Ne yaparım? Muhtemelen "tatil" kelimesiyle arama yaparım.
					- Sonra "Çeşme" kelimesiyle arama yaparım.
					- Belki "otel", "deniz" gibi diğer anahtar kelimeleri test ederim.
					- Diyelim ki, "otel" kelimesini aratınca, ilgimi çeken bazı Nnnler çıktı.
					- Otelle ilgili nasıl bir Nnn çıkabilir?
					- "Plajı en güzel otel?"
					- "Çocuklarınızla gittiğinizde sizi hayrete düşürecek oteller"
					- "Hayvansever otel". Bunda bir duygu. Biraz heyecan oluştur.
					- "Sizi korkutacak, veya tüylerinizi ürpertecek hayvanlarla dolu oteller"
					- Duygu oluşturamazsan, zihinsel sınırlarını kaldıramazsın. Uçlarda dolaşmalısın.
					- "Çocuklarınızla gittiğinizde sizi hayrete düşürecek oteller"
					- Burada resimler geldi. Orjinal bir disney land tarzı bir otel buldum diyelim. Büyük kaydırakların olduğu.
					- Bir anda dikkatimi çekti.
					- "Aaa ben de buraya gideyim" içimden geçti.
					- Fiyatı nedir acaba? Yer var mıdır? Sorular aklımdan geçti.
					- Hala ama kendi deneyimimi paylaşamadım.
					- Belki benim Çeşme'yle ilgili paylaşacağım uygun bir soru bulamamış olabilirim.
					- Çeşme'de çocuklarla yemek yenilecek en güzel plajları paylaşmak istiyorum.
					- Tam olarak onu bulamadım.
					- Tekrar bir arama yapabilirim.
					- Bulduğum ilgimi çeken sorularını fav listeme koyabilirim.
					- Hiç istediğim soruyu bulamazsam da kendim eklenmesi için bir talepte bulunabilirim.
