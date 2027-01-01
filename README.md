# LocalTextAI

Türkçe metinleri bilgisayarındaki bir dil modeliyle çözümleyen küçük API. Metni gönderiyorsun; özetini, ana maddelerini, duygusunu ve konularını JSON olarak geri veriyor. Model [Ollama](https://ollama.com) üzerinden yerelde çalıştığı için metin bilgisayarından çıkmıyor.

## Kurulum

Python 3 ve Ollama gerekiyor.

```bash
ollama pull llama3.1
pip install -r requirements.txt
```

## Çalıştırma

```bash
uvicorn app.main:app --reload
```

API `http://localhost:8000` adresinde açılır. Tarayıcıdan denemek için `http://localhost:8000/docs` sayfasını aç.

Başka bir model kullanmak için `OLLAMA_MODEL` ortam değişkenini ayarla. PowerShell'de:

```powershell
$env:OLLAMA_MODEL = "model-adi"
```

Sunucuyu açmadan, yalnızca komut satırından denemek için:

```bash
python test_ollama.py
```

## Kullanım

| Yol | Ne yapar |
|---|---|
| `GET /` | API'nin çalıştığını bildirir |
| `POST /analyze` | Gönderilen metni çözümler |

`/analyze` isteğinin gövdesi:

```json
{ "text": "Yeni kütüphane bugün açıldı. Öğrenciler sessiz çalışma odalarını çok beğendi, ama kafeterya henüz hazır değil." }
```

Yanıttaki alanlar:

| Alan | İçerik |
|---|---|
| `summary` | Metnin kısa özeti |
| `bullet_points` | Ana maddeler |
| `sentiment` | Duygu: `positive`, `negative` ya da `neutral` |
| `topics` | Konular |

Sonucu model ürettiği için her zaman bu kalıba tam uymayabilir. Yanıt JSON olarak okunamazsa API, `error` alanıyla birlikte modelin ham çıktısını döndürür.

## Dosyalar

- `app/main.py`: FastAPI uygulaması
- `test_ollama.py`: komut satırından deneme betiği
