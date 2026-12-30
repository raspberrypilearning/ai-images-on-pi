## Komut dosyasını çalıştırın

\--- task ---

Aşağıdaki komutu terminale yazın ve çalıştırmak için <kbd>Giriş</kbd> tuşuna basın:

```bash
./run_sd.sh
```

\--- /task ---

\--- task ---

Sizden bir komut girmeniz istenecektir. Bu, oluşturmak istediğiniz görüntünün açıklamasıdır. Bu komut, istenen sahneyi veya nesneyi tanımlayarak görüntü oluşturma sürecini yönlendirir. Yapay zekâ görüntü oluşturucuya komut verme hakkında daha fazla bilgi edinmek istiyorsanız, [buradaki projeye göz atın](https://projects.raspberrypi.org/en/projects/ai-image-prompt/){:target="_blank"}.

```bash
Komutu girin: Bir kedi
```

<kbd>Giriş</kbd> tuşuna basın.

\--- /task ---

\--- task ---

Ardından adım sayısını girin. Bu durum görüntünün kalitesini etkiler. Daha fazla adım, modelin çıktıyı iyileştirme konusunda daha fazla fırsata sahip olması nedeniyle genellikle daha yüksek kaliteli görüntülerle sonuçlanır. 4 GB RAM'e sahip bir Raspberry Pi 5'te her adım yaklaşık 1 dakika sürüyor.

```bash
Adım sayısını girin: 5
```

<kbd>Giriş</kbd> tuşuna basın.

\--- /task ---

\--- task ---

Resim dosyasının adını girin. Oluşturulan resmin kaydedileceği isim budur.

```bash
Çıktı görsel dosyasının adını girin: cat.png
```

<kbd>Giriş</kbd> tuşuna basın.

\--- /task ---

\--- task ---

Görüntünün oluşturulmasını bekleyin.

Komut dosyası, girdiğiniz bilgilerle çalışarak görüntüyü oluşturacaktır. Bu işlem, adımların sayısına ve bilgisayarınızın performansına bağlı olarak birkaç dakika sürebilir.

\--- /task ---

\--- task ---

Çıktıyı kontrol edin.

İşlem tamamlandığında, oluşturulan görüntü belirtilen dosya adıyla mevcut dizine kaydedilecektir.

![Büyük, anlamlı gözleri ve pembe burnu olan turuncu ve beyaz bir yavru kedi tahta bir yüzeyin üzerinde oturuyor. Yavru kedinin boynunda pembe bir fiyonk var. Arka planda, yumuşak pembe bir fonun önünde lavanta dalları ve çuval bezine sarılı bir demet lavanta çiçeği görülüyor.](images/cat.jpg)

\--- /task ---

Bu adımları izleyerek, komut dosyasını kullanarak kolayca görüntüler oluşturabilirsiniz. Komut, görüntünün neyi tasvir edeceğini tanımlar, adım sayısı kalitesini etkiler ve ad, kaydedildiğinde dosyanın adını belirler.

Görsellerinizi oluşturmanın keyfini çıkarın!
