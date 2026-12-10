Uruchomienie modelu lokalnie zależy od **pojemności pamięci VRAM lub pamięci zunifikowanej (Unified Memory)** oraz **przepustowości pamięci**, a nie bezpośrednio od liczby tranzystorów w układzie. Liczba tranzystorów i rdzeni to cecha fizyczna konkretnego CPU/GPU, natomiast przy lokalnym odpalaniu w kwantyzacji 4-bit (np. Q4_K_M lub MXFP4) wagi modelu zajmują około 0,55–0,65 GB na każdy 1 mld parametrów (plus pamięć na kontekst KV cache).

Warto też doprecyzować nazewnictwo:

* **Ollama** to środowisko uruchomieniowe (runtime) do lokalnego odpalania modeli, a nie rodzina modeli.
* **OpenClaw** (często mylone z *openclaud*) to otwarty framework agentowy uruchamiany na własnym sprzęcie lub serwerze, który łączy narzędzia, pamięć i harmonogramy z wybranym modelem lokalnym lub API.
* **Claude** (Anthropic), **Amazon Nova** oraz zamknięte modele **GPT** są udostępniane w chmurze / przez API (nie mają publicznych wag do pobrania na dysk, z wyjątkiem otwartych modeli **OpenAI `gpt-oss**`).

---

### Zestawienie ~50 modeli — od najmniejszych do największych (parametry, sprzęt, możliwości AI)

Dla przejrzystości poniższa lista obejmuje **50 modeli** uszeregowanych rosnąco według rozmiaru: najpierw modele z podaną liczbą parametrów (od najmniejszych do największych, z podziałem na wagi otwarte oraz wybrane modele zamknięte z podanymi parametrami), a na końcu modele chmurowe bez publicznie ujawnionej liczby parametrów (Claude, Amazon Nova).

Kolumny **Min.** i **Zal.** podają łączną pamięć (VRAM w GPU lub Unified RAM / systemową RAM) potrzebną przy kwantyzacji 4-bitowej wraz z typowymi klasami rdzeni i tranzystorów.

| Lp. | Model | Dostawca / Rodzina | Parametry (całk. / akt.) | Min. pamięć (VRAM/RAM) | Zal. pamięć (VRAM/RAM) | Przykładowy sprzęt (rdzenie i tranzystory) | Główne możliwości AI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **SmolLM2 135M** | Hugging Face | 135M (gęsty) | 1 GB | 2 GB | 4 rdzenie CPU / iGPU | Ekstremalnie szybkie zadania tekstowe, klasyfikacja, edge |
| 2 | **Gemma 3 270M** | Google | 270M (gęsty) | 1 GB | 2 GB | 4 rdzenie CPU / iGPU | Lekkie zadania na urządzeniach brzegowych i mobilnych |
| 3 | **Qwen 2.5 0.5B** | Alibaba | 0,5B (gęsty) | 1,5 GB | 3 GB | 4 rdzenie CPU / iGPU | Podstawowy czat, instrukcje, prosty kod |
| 4 | **Qwen 2.5-Coder 0.5B** | Alibaba | 0,5B (gęsty) | 1,5 GB | 3 GB | 4 rdzenie CPU / iGPU | Dopełnianie kodu (FIM) i prosty asystent kodowania |
| 5 | **Qwen 3 0.6B** | Alibaba | 0,6B (gęsty) | 1,5–2 GB | 4 GB | 4 rdzenie CPU / iGPU | Tryb rozumowania (thinking), obsługa narzędzi (tools) |
| 6 | **Qwen 3.5 0.8B** | Alibaba | 0,8B (gęsty) | 2 GB | 4 GB | 4 rdzenie CPU / iGPU | Hybrydowa atencja, natywna multimodalność, wielojęzyczność |
| 7 | **Llama 3.2 1B** | Meta | 1B (gęsty) | 2–3 GB | 4–6 GB | 4–6 rdzeni CPU / iGPU | Lekki czat, urządzenia mobilne i edge |
| 8 | **TinyLlama 1.1B** | Społeczność | 1,1B (gęsty) | 2–3 GB | 4–6 GB | 4–6 rdzeni CPU / iGPU | Kompaktowy czat na słabszym sprzęcie i systemach edge |
| 9 | **DeepSeek-R1-Distill 1.5B** | DeepSeek | 1,5B (gęsty) | 4 GB | 8 GB | 6 rdzeni CPU / iGPU | Destylowane rozumowanie krok po kroku (CoT), matematyka |
| 10 | **SmolLM2 1.7B** | Hugging Face | 1,7B (gęsty) | 4 GB | 6–8 GB | 6 rdzeni CPU / iGPU | Szybkie przetwarzanie tekstu, podsumowania na małej pamięci |
| 11 | **Gemma 4 E2B** | Google | 2B klasa (edge) | 4 GB | 6–8 GB | 6 rdzeni CPU / GTX 1650 (896 CUDA, 4,7 mld tranz.) | Praca na telefonach/laptopach, rozumowanie, kod, multimodalność |
| 12 | **Qwen 3.5 2B** | Alibaba | 2B (gęsty) | 4 GB | 8 GB | 6 rdzeni CPU / GTX 1650 (896 CUDA, 4,7 mld tranz.) | Natywne wejście multimodalne, narzędzia, tryb myślenia |
| 13 | **Llama 3.2 3B** | Meta | 3B (gęsty) | 4–6 GB | 8 GB | 6 rdzeni CPU / GTX 1650 (896 CUDA, 4,7 mld tranz.) | Uniwersalny model na laptopy i słabsze stacje, narzędzia |
| 14 | **DeepSeek-OCR 3B** | DeepSeek | 3B | 6–8 GB | 8–12 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Rozpoznawanie dokumentów i tekstu z obrazów (OCR, wizja) |
| 15 | **Ministral 3 3B** | Mistral AI | 3B (gęsty) | 4–6 GB | 8 GB | 6 rdzeni CPU / GTX 1650 (896 CUDA, 4,7 mld tranz.) | Wdrożenia edge, analiza tekstu, szybkie odpowiedzi |
| 16 | **Phi-4 Mini 3.8B** | Microsoft | 3,8B (gęsty) | 6 GB | 8–12 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Logika, instrukcje, kompaktowa praca na małym sprzęcie |
| 17 | **Gemma 4 E4B** | Google | 4B klasa (edge) | 6–8 GB | 12 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Rozumowanie, wejście wizyjne/audio, agenty i kod |
| 18 | **Qwen 3.5 4B** | Alibaba | 4B (gęsty) | 6–8 GB | 12 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Multimodalność, rozumowanie, wiele języków, narzędzia |
| 19 | **Mistral 7B (v0.3)** | Mistral AI | 7B (gęsty) | 8 GB | 12–16 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Szybki model ogólny, wywoływanie funkcji (function calling) |
| 20 | **DeepSeek-R1-Distill 7B** | DeepSeek | 7B (gęsty) | 8 GB | 16 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Silne rozumowanie matematyczne i logiczne w małej skali |
| 21 | **Llama 3.1 / 3.3 8B** | Meta | 8B (gęsty) | 8 GB | 16 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Czat, podsumowania, RAG, narzędzia, bogaty ekosystem |
| 22 | **Ministral 3 8B** | Mistral AI | 8B (gęsty) | 8 GB | 16 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Praca z obrazem na skromnym sprzęcie, zwięzłe odpowiedzi |
| 23 | **Granite 4.2 8B** | IBM | 8B (gęsty) | 8 GB | 16 GB | 6–8 rdzeni CPU / RTX 3060 (3072 CUDA, 18,9 mld tranz.) | Kodowanie, wywoływanie narzędzi, zadania agentowe |
| 24 | **Qwen 3.5 9B** | Alibaba | 9B (gęsty) | 8–10 GB | 16 GB | 8 rdzeni CPU / RTX 4060 (3072 CUDA, 18,9 mld tranz.) | Wywoływanie narzędzi, agenty, rozumowanie, wizja, wiele języków |
| 25 | **Gemma 4 12B** | Google | 12B (gęsty) | 10–12 GB | 16 GB | 8 rdzeni CPU / RTX 4070 (5888 CUDA, 35,8 mld tranz.) | Rozumowanie, kod, zadania agentowe, rozumienie multimodalne |
| 26 | **DeepSeek-R1-Distill 14B** | DeepSeek | 14B (gęsty) | 12–16 GB | 24–32 GB | 8 rdzeni CPU / RTX 4070 (5888 CUDA, 35,8 mld tranz.) | Rozumowanie wieloetapowe, matematyka i kod |
| 27 | **Phi-4 14B** | Microsoft | 14B (gęsty) | 12–16 GB | 24–32 GB | 8 rdzeni CPU / RTX 4070 (5888 CUDA, 35,8 mld tranz.) | Rozumowanie i logika na średnim sprzęcie |
| 28 | **gpt-oss-20b** | OpenAI | 20,9B całk. / 3,6B akt. (MoE) | 16 GB | 24 GB | 8–12 rdzeni CPU / RTX 4060 Ti 16GB (4352 CUDA, 22,9 mld tranz.) | Otwarte wagi (Apache 2.0), rozumowanie, narzędzia, agenty |
| 29 | **Gemma 4 26B-A4B** | Google | 25,2B całk. / 3,8B akt. (MoE) | 16–20 GB | 24–32 GB | 8–12 rdzeni CPU / RTX 3090 (10496 CUDA, 28,3 mld tranz.) | Szybkie MoE, rozumowanie, agenty, kod, multimodalność |
| 30 | **Qwen 3.5 27B** | Alibaba | 27B (gęsty) | 20–24 GB | 32 GB | 8–12 rdzeni CPU / RTX 3090 (10496 CUDA, 28,3 mld tranz.) | Multimodalność, agenty wizualne, kod i analiza |
| 31 | **Qwen 3.8 27B** | Alibaba | 27B | 20–24 GB | 32 GB | 8–12 rdzeni CPU / RTX 3090 (10496 CUDA, 28,3 mld tranz.) | Rozumowanie, kod, praca lokalna na 24 GB VRAM / 32 GB RAM |
| 32 | **Nemotron Cascade 2 30B** | NVIDIA | 30B | 20–24 GB | 32 GB | 8–12 rdzeni CPU / RTX 3090 (10496 CUDA, 28,3 mld tranz.) | Zoptymalizowane wnioskowanie lokalne, rozumowanie |
| 33 | **Gemma 4 31B** | Google | 30,7B (gęsty) | 20–24 GB | 32 GB | 12 rdzeni CPU / RTX 4090 (16384 CUDA, 76,3 mld tranz.) | Rozumowanie, kod, agenty, multimodalność, 256K kontekstu |
| 34 | **DeepSeek-R1-Distill 32B** | DeepSeek | 32B (gęsty) | 24 GB | 32–64 GB | 12 rdzeni CPU / RTX 3090 lub 4090 (10496–16384 CUDA) | Głębokie rozumowanie, matematyka, programowanie |
| 35 | **Qwen 3.6 35B-A3B** | Alibaba | 35B całk. / 3B akt. (MoE) | 24 GB | 32–64 GB | 12 rdzeni CPU / RTX 4090 (16384 CUDA, 76,3 mld tranz.) | Bardzo szybkie MoE, wywoływanie narzędzi, wielojęzyczność |
| 36 | **Qwen 4 35B-A3B** | Alibaba | 35B całk. / 3B akt. (MoE) | 34 GB | 64 GB | 12–16 rdzeni CPU / Mac mini 64 GB | Wysoka szybkość dzięki 3B aktywnym parametrom, analiza danych |
| 37 | **Llama 3.3 70B** | Meta | 70B (gęsty) | 48–64 GB | 64–96 GB | 16–24 rdzenie CPU / 2× RTX 3090 lub Mac Studio 64 GB | Wszechstronny model ogólny, analiza, instrukcje, narzędzia |
| 38 | **DeepSeek-R1-Distill 70B** | DeepSeek | 70B (gęsty) | 48–64 GB | 64–96 GB | 16–24 rdzenie CPU / 2× RTX 3090/4090 | Rozumowanie, matematyka i kod na wysokim poziomie |
| 39 | **gpt-oss-120b** | OpenAI | 116,8B całk. / 5,1B akt. (MoE) | 64–80 GB | 96–128 GB | 16–32 rdzeni CPU / 80 GB GPU lub Mac Studio 128 GB | Otwarte wagi (Apache 2.0), rozumowanie, łączenie wywołań narzędzi, przeglądanie |
| 40 | **Mistral Small 4** | Mistral AI | 119B całk. / 6,5B akt. (MoE) | 64–80 GB | 96–128 GB | 16–32 rdzeni CPU / 80 GB GPU lub Mac Studio 128 GB | Kompaktowe MoE na licencji Apache 2.0, kod i zadania ogólne |
| 41 | **Qwen 3.5 122B** | Alibaba | 122B całk. / 10B akt. (MoE) | 64–80 GB | 128 GB | 24–32 rdzeni CPU / Mac Studio 128 GB | Silne kodowanie, agenty, multimodalność, duża baza wiedzy |
| 42 | **Tencent Hy4 Flash** | Tencent | 220B całk. (MoE) | 132–160 GB | 256 GB | 24–32 rdzeni CPU / stacja z pamięcią 256 GB+ | Wysoka dokładność w analizie i rozumowaniu przy mniejszym zapotrzebowaniu na pamięć |
| 43 | **DeepSeek-V4-Flash** | DeepSeek | ~284B całk. / ~13B akt. (MoE) | 160–192 GB | 256–384 GB | 32+ rdzeni CPU / klaster GPU lub serwer 256 GB+ | 1M kontekstu, szybkie rozumowanie, kodowanie agentowe, wyszukiwanie |
| 44 | **DeepSeek-V4.1-Flash** | DeepSeek | 552B całk. / 8B wej., 16B wyj. (MoE) | 280–320 GB | 512 GB | 32–64 rdzeni CPU / serwer lub 512 GB Mac Studio | Natywna multimodalność (wizja), 1M kontekstu, skompresowany KV cache, narzędzia |
| 45 | **DeepSeek-R1 / V3 / V3.2** | DeepSeek | 671B–685B całk. / 37B akt. (MoE) | 360–400 GB | 512 GB+ | 32–64 rdzeni CPU / wielokartowy serwer GPU | Rozumowanie CoT, kod, matematyka, wieloetapowe planowanie |
| 46 | **GLM-5.2 / GLM-5.3** | Z.ai / Zhipu | 753B całk. (MoE) | 384–450 GB | 512–768 GB | 32–64 rdzeni CPU / serwer z dużą pamięcią | 1M kontekstu, silne kodowanie i zadania agentowe |
| 47 | **DeepSeek-V4-Pro** | DeepSeek | ~1,6T całk. / ~49B akt. (MoE) | 800 GB+ | 1 TB+ | Wielowęzłowy klaster GPU / serwery klasy enterprise | Flagowe rozumowanie, 1M kontekstu, zaawansowany kod i nauka |
| 48 | **Kimi K3 / K3.1 Pro** | Moonshot AI | 2,8T całk. / 104B akt. (MoE) | 1,56 TB+ | 1,6 TB+ | Wielowęzłowy klaster GPU | Natywna wizja, 1M kontekstu, długie kodowanie, modelowanie finansowe, agenty |
| 49 | **Amazon Nova (Micro, Lite, Pro, Premier, 2 Lite, 2 Pro, 2 Sonic)** | Amazon (AWS) | Liczba parametrów nieujawniona (chmura Bedrock) | Brak lokalnych wag | Brak lokalnych wag | Infrastruktura AWS Bedrock (tylko API / chmura) | Tekst, obraz, wideo, mowa (speech-to-speech w Sonic), do 1M kontekstu, agenty (Nova Act) i destylacja |
| 50 | **Claude (Haiku 5.5, Sonnet 5.5, Opus 5.5, Fable 5.2, Mythos 5.2)** | Anthropic | Liczba parametrów nieujawniona (chmura / API) | Brak lokalnych wag | Brak lokalnych wag | Infrastruktura Anthropic / AWS / GCP (tylko API / chmura) | Do 1M kontekstu, adaptacyjne myślenie, długie zadania agentowe, kodowanie, praca na komputerze |

---

### Jak czytać możliwości AI i wymagania w praktyce

* **Rozumowanie (Reasoning / Thinking):** Modele rozumujące (np. rodzina *DeepSeek-R1*, *gpt-oss*, nowsze wersje *Qwen*, *Gemma 4* czy *Claude* z adaptacyjnym myśleniem) generują wewnętrzny łańcuch rozumowania przed odpowiedzią. Poprawia to wynik w matematyce, kodzie i planowaniu, ale wydłuża czas do pierwszego tokenu i zużywa więcej tokenów wyjściowych.
* **Agenty i narzędzia (Tool Calling / Agents):** Modele z natywnym wsparciem narzędzi i środowisk takich jak **OpenClaw** potrafią wywoływać funkcje, edytować pliki, uruchamiać polecenia powłoki, przeszukiwać sieci i realizować wieloetapowe zadania w tle.
* **Multimodalność i okno kontekstowe:** Część modeli obsługuje wyłącznie tekst, inne przyjmują obrazy, dokumenty, wideo lub dźwięk (np. wybrane warianty *Gemma*, *Qwen*, *Kimi*, *DeepSeek-V4.1-Flash*, *Amazon Nova* czy *Claude*). Długi kontekst (np. 128K do 1M tokenów) wymaga dodatkowej pamięci na **KV cache** — przy dużym oknie kontekstowym zapotrzebowanie na VRAM/RAM rośnie ponad sam rozmiar wag modelu.