
# Multimedia – Practice Set 02
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Medium  
**Total Questions:** 20  
**Topic:** Digital Audio and Audio Compression

### Topics Covered in Set 02
1. Analog and Digital Audio
2. Audio Digitization
3. Sampling and Quantization
4. Pulse Code Modulation (PCM)
5. Bit Depth and Bit Rate
6. Audio File Size Calculation
7. MIDI
8. Audio Formats
9. Audio Compression
10. Audio Codecs

**Instructions:**
- Each question has six options.
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check the correct answer.

---

### Q1. Which of the following processes converts an analog audio signal into digital form?

A. Modulation only  
B. Analog-to-Digital Conversion  
C. Digital-to-Analog Conversion  
D. Amplification only  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Analog-to-Digital Conversion**

**Explanation:**

Analog-to-Digital Conversion (ADC) converts continuous analog signals into digital data.

The main steps are:
1. Sampling
2. Quantization
3. Encoding

</details>

---

### Q2. Which process measures the amplitude of an analog signal at regular time intervals?

A. Sampling  
B. Quantization  
C. Encoding  
D. Compression  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Sampling**

**Explanation:**

Sampling measures the amplitude of an analog signal at regular time intervals.

The number of samples taken per second is called the sampling rate or sampling frequency.

</details>

---

### Q3. What is quantization in digital audio?

A. Dividing audio into different channels  
B. Assigning sampled amplitudes to discrete levels  
C. Increasing the audio frequency  
D. Removing all background noise  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Assigning sampled amplitudes to discrete levels**

**Explanation:**

Quantization converts the continuous amplitude values of sampled signals into a finite number of discrete amplitude levels.

It introduces a small difference called quantization error or quantization noise.

</details>

---

### Q4. If an audio system uses 8 bits per sample, how many quantization levels are possible?

A. 8  
B. 16  
C. 128  
D. 256  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. 256**

**Explanation:**

The number of quantization levels is:

2ⁿ

Where n = number of bits.

For 8 bits:

2⁸ = 256 levels.

</details>

---

### Q5. What does PCM stand for in digital audio?

A. Pulse Code Modulation  
B. Phase Code Modulation  
C. Pulse Channel Multiplexing  
D. Parallel Code Management  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Pulse Code Modulation**

**Explanation:**

PCM is a method of representing analog signals digitally.

It involves sampling, quantization and encoding of the sampled values.

It is commonly used in digital audio systems.

</details>

---

### Q6. Which of the following is a characteristic of PCM?

A. It represents sampled signal values using digital codes  
B. It stores only text information  
C. It eliminates the need for sampling  
D. It is exclusively used for image compression  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It represents sampled signal values using digital codes**

**Explanation:**

PCM converts sampled signal amplitudes into binary representations.

It is widely used in digital audio recording and communication.

</details>

---

### Q7. What is the bit depth of standard CD-quality audio?

A. 8 bits  
B. 12 bits  
C. 16 bits  
D. 24 bits  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 16 bits**

**Explanation:**

Standard audio CD quality uses:

- Sampling rate: 44.1 kHz
- Bit depth: 16 bits
- Channels: 2 (stereo)

</details>

---

### Q8. What is the approximate uncompressed bit rate of CD-quality stereo audio?

A. 705.6 kbps  
B. 1,411.2 kbps  
C. 44.1 kbps  
D. 128 kbps  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 1,411.2 kbps**

**Explanation:**

Bit rate = Sampling rate × Bit depth × Number of channels

= 44,100 × 16 × 2

= 1,411,200 bits per second

= 1,411.2 kbps.

</details>

---

### Q9. An audio recording has a sampling rate of 8,000 samples/second, a bit depth of 8 bits and one channel. What is its uncompressed bit rate?

A. 8 kbps  
B. 16 kbps  
C. 32 kbps  
D. 64 kbps  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. 64 kbps**

**Explanation:**

Bit rate = Sampling rate × Bit depth × Number of channels

= 8,000 × 8 × 1

= 64,000 bits/second

= 64 kbps.

</details>

---

### Q10. Which of the following is primarily used to represent musical performance instructions rather than recorded sound waveforms?

A. WAV  
B. MIDI  
C. MP3  
D. FLAC  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. MIDI**

**Explanation:**

MIDI stands for Musical Instrument Digital Interface.

It stores musical instructions such as:
- Notes
- Pitch
- Duration
- Velocity
- Instrument selection

MIDI does not normally store the actual recorded sound waveform.

</details>

---

### Q11. Which of the following is a major advantage of MIDI files?

A. They always contain high-quality recorded vocals  
B. They can represent musical instructions using relatively little storage  
C. They cannot be edited  
D. They store only video information  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. They can represent musical instructions using relatively little storage**

**Explanation:**

MIDI stores performance data rather than complete audio recordings.

Therefore, MIDI files are generally much smaller than recorded audio files.

The actual sound depends on the synthesizer or sound module used for playback.

</details>

---

### Q12. Which audio format is commonly associated with MPEG-1 or MPEG-2 Audio Layer III?

A. WAV  
B. MP3  
C. AIFF  
D. MIDI  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. MP3**

**Explanation:**

MP3 stands for MPEG Audio Layer III.

It is a widely used lossy audio compression format that reduces file size by removing audio information considered less perceptually important.

</details>

---

### Q13. Which of the following is a lossless audio compression format?

A. MP3  
B. AAC  
C. FLAC  
D. Ogg Vorbis  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. FLAC**

**Explanation:**

FLAC stands for Free Lossless Audio Codec.

It compresses audio without losing the original audio information. The original audio can be reconstructed exactly after decompression.

</details>

---

### Q14. Which of the following audio formats commonly uses lossy compression?

A. MP3  
B. AAC  
C. Ogg Vorbis  
D. All of the above  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

MP3, AAC and Ogg Vorbis are commonly used lossy audio compression formats.

They reduce file size by discarding audio information based on perceptual audio coding techniques.

</details>

---

### Q15. Which technique reduces audio file size by removing information that is less noticeable to human hearing?

A. Lossless compression  
B. Lossy compression  
C. File encryption  
D. Sampling only  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Lossy compression**

**Explanation:**

Lossy compression reduces file size by permanently removing some information.

Perceptual audio coding uses characteristics of human hearing to discard less noticeable components.

Examples include MP3 and AAC.

</details>

---

### Q16. What is the main purpose of an audio codec?

A. To encode and decode digital audio  
B. To increase monitor brightness  
C. To manage computer memory only  
D. To create database tables  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To encode and decode digital audio**

**Explanation:**

A codec is a coder-decoder.

An audio codec is used to encode audio data for storage or transmission and decode it for playback.

Some codecs also perform compression.

</details>

---

### Q17. An uncompressed mono audio file has a sampling rate of 10,000 Hz, a bit depth of 8 bits and a duration of 10 seconds. What is its approximate size in bytes, ignoring headers and metadata?

A. 10,000 bytes  
B. 50,000 bytes  
C. 100,000 bytes  
D. 800,000 bytes  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 100,000 bytes**

**Explanation:**

File size = Sampling rate × Bit depth × Channels × Duration ÷ 8

= 10,000 × 8 × 1 × 10 ÷ 8

= 100,000 bytes.

</details>

---

### Q18. Which of the following statements about stereo audio is correct?

A. It uses two audio channels  
B. It always uses one audio channel  
C. It cannot be digitally recorded  
D. It contains only video information  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It uses two audio channels**

**Explanation:**

Stereo audio generally uses two separate channels:

- Left channel
- Right channel

This creates a sense of spatial sound.

</details>

---

### Q19. What happens to the number of quantization levels when the bit depth is increased from 8 bits to 16 bits?

A. It becomes half  
B. It becomes double  
C. It becomes 256 times larger  
D. It remains unchanged  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. It becomes 256 times larger**

**Explanation:**

Number of quantization levels = 2ⁿ

For 8 bits: 2⁸ = 256

For 16 bits: 2¹⁶ = 65,536

Ratio = 65,536 ÷ 256 = 256.

</details>

---

### Q20. Which of the following statements about quantization error is correct?

A. It is the difference between the actual sampled amplitude and its quantized value  
B. It is always zero in practical digital audio systems  
C. It occurs only during video compression  
D. It increases the sampling frequency automatically  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It is the difference between the actual sampled amplitude and its quantized value**

**Explanation:**

Quantization error occurs because continuous sample amplitudes are mapped to a finite set of discrete levels.

Increasing bit depth generally reduces quantization error for a given signal range.

</details>

---

## Quick Revision

| Topic | Important Concept |
|---|---|
| ADC | Converts analog signals into digital form |
| Sampling | Measures signal amplitude at regular intervals |
| Quantization | Maps samples to discrete amplitude levels |
| PCM | Pulse Code Modulation |
| Quantization Levels | 2ⁿ |
| CD Audio | 44.1 kHz, 16-bit, stereo |
| PCM Bit Rate | Sampling rate × Bit depth × Channels |
| MIDI | Stores musical performance instructions |
| MP3 | Lossy audio compression |
| FLAC | Lossless audio compression |
| AAC | Lossy audio compression |
| Ogg Vorbis | Lossy audio compression |
| Audio Codec | Encodes and decodes audio |
| Stereo | Two audio channels |
| Quantization Error | Difference between actual and quantized values |
| Bit Depth | Determines the number of quantization levels |

---

## Important Formulas

**1. Number of Quantization Levels**

Number of levels = 2ⁿ

**2. Uncompressed Audio Bit Rate**

Bit Rate = Sampling Rate × Bit Depth × Number of Channels

**3. Uncompressed Audio File Size**

File Size (bytes) = (Sampling Rate × Bit Depth × Channels × Duration) ÷ 8

**4. Nyquist Sampling Rate**

Minimum Sampling Rate = 2 × Highest Frequency Component

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
