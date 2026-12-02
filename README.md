<div align="center">

<img src="assets/banner.svg" alt="SONIRRA - Sleep & Relax" width="100%"/>

<br/>

![Android](https://img.shields.io/badge/Android-6C8EF5?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-6C8EF5?style=for-the-badge&logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack_Compose-6C8EF5?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-6C8EF5?style=for-the-badge&logo=firebase&logoColor=white)
![Media3](https://img.shields.io/badge/Media3-8B6CF5?style=for-the-badge&labelColor=0A0E1A&color=8B6CF5)

<br/>

<a href="https://play.google.com/store/apps/details?id=com.sonirra"><img src="https://img.shields.io/badge/GET_IT_ON-Google_Play-6C8EF5?style=for-the-badge&logo=googleplay&logoColor=white&labelColor=000000" alt="Google_Play"/></a> <a href="https://izstudio.web.app/en/apps/sonirra/"><img src="https://img.shields.io/badge/LEARN_MORE-Website-6C8EF5?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=000000" alt="Website"/></a>


**A sleep-sounds mixer for Android: rain, ocean, fire and white noise, blended your way.**

</div>

> **Showcase repository.** This page presents the product and the engineering behind it. The source code is private.

---

## Brand

<div align="center">
<img src="assets/screens/logo.png" width="220" alt="SONIRRA logo"/>
</div>

## What it does

| | |
|---|---|
| **Moonlit Places** | Version 3.0 redesign: scenes for the night, with a Tonight, Library and You tab |
| **Sound mixer** | 21 sounds and scenes blended with their own volumes: 3 at once free, 8 with PRO |
| **Sleep timer** | 15, 30 and 60 minutes free; 90, up to 12 hours and endless with PRO; gentle 30 second fade |
| **Saved mixes** | 12 ready-made mixes, plus your own favourites |
| **Background play** | Seamless loops with the screen off, lock-screen controls and headphone handling |
| **PRO** | Subscription or lifetime unlock, with an offline sound pack |
| **Night Pass** | Watch one voluntary rewarded ad to unlock PRO for 6 hours |
| **Languages** | English and Bulgarian |

## Engineering

| Area | Approach |
|---|---|
| App | Kotlin, Jetpack Compose, Hilt, Room with exported schemas |
| Audio | Media3, seamless loops, foreground service with MediaSession and audio focus |
| Content | Firebase Storage streaming with an offline cache for the PRO pack |
| Monetisation | Play Billing 8 (monthly, yearly with trial, lifetime) and consent-first ad mediation (Unity, Meta) |
| Ads | Consent form before any ad, native ads, voluntary rewarded unlock, app-open ads with frequency caps |
| Quality | Unit tests for billing rights, playback limits and offers; release builds with R8 |
| Release | Play listing in two languages, privacy policy and Data safety kept with the project |

## Design language

<table>
<tr>
<td bgcolor="#050816" width="110" align="center"><b><font color="#FFFFFF">#050816</font></b><br/><sub><font color="#FFFFFF">night</font></sub></td>
<td bgcolor="#161E3A" width="110" align="center"><b><font color="#FFFFFF">#161E3A</font></b><br/><sub><font color="#FFFFFF">dusk blue</font></sub></td>
<td bgcolor="#C9D1FF" width="110" align="center"><b>#C9D1FF</b><br/><sub>moon</sub></td>
<td bgcolor="#B98CFF" width="110" align="center"><b>#B98CFF</b><br/><sub>dusk</sub></td>
<td bgcolor="#6FE3C1" width="110" align="center"><b>#6FE3C1</b><br/><sub>aurora</sub></td>
<td bgcolor="#FFC38A" width="110" align="center"><b>#FFC38A</b><br/><sub>ember</sub></td>
</tr>
</table>

Moonlit Places: a dark, low-glare interface for bedtime. Each sound family has its own scene gradient, the text is never pure white, and the warm ember tone is kept for fire.

---

<div align="center">

Built by [@ivaylozhivkov88](https://github.com/ivaylozhivkov88)

</div>
