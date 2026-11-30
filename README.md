<div align="center">

<img src="app/src/main/res/drawable-nodpi/ic_launcher_foreground.png" alt="Logo da Nanã" width="140" />

# Nanã

### Acolher quem acolhe

Aplicativo Android para mães negras e pardas na gestação e no pós-parto:<br/>
acolhimento, informação de qualidade, rede de apoio e defesa dos seus direitos.

<br/>

![Android](https://img.shields.io/badge/Android_8.0+-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)

**[📖 Guia de uso](docs/COMO-USAR.md)** · **[🗄️ API e regras](https://github.com/peonia-nana/nana-api)** · **[💜 Organização](https://github.com/peonia-nana)**

</div>

---

## 💜 Sobre

A **Nanã** é um aplicativo focado no acolhimento, na escuta ativa e na segurança de mães na gestação e no pós-parto, com atenção especial ao combate à violência obstétrica e às iniquidades raciais no sistema de saúde.

> A Nanã não substitui o acompanhamento com profissionais de saúde.

## 📱 Funcionalidades

| | Tela | O que faz |
|:---:|---|---|
| 🏠 | **Início** | "Como você está hoje?" e atalhos para a fase de cada mãe, a comunidade, os direitos e a saúde |
| 📓 | **Diário** | Calendário com cores por sentimento e espaço para escrever livremente. Só a mãe vê |
| ⚖️ | **Direitos** | Acompanhante, plano de parto, consentimento, vínculo com a maternidade e pós-parto, com a lei de cada um |
| 🩺 | **Sua saúde** | Conteúdos sobre gestação, pós-parto e saúde mental, com as fontes científicas citadas |
| 💬 | **Apoio** | Grupos de conversa entre mães: Amamentação, Gestação, Pós-parto e Saúde mental |
| 🔔 | **Notificações** | Lembrete do diário, mensagens dos grupos, conteúdos novos e dicas de bem-estar |
| 🔒 | **Meus dados** | Ver, baixar ou apagar tudo o que o app guarda |

Passo a passo de cada tela no **[guia de uso](docs/COMO-USAR.md)**.

## 🚀 Como rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/peonia-nana/Nana.git
   ```
2. No **Android Studio** (Ladybug 2024.2 ou mais recente): **File › Open** e escolha a pasta `Nana`.
3. Espere o Gradle sincronizar e clique em **Run ▶** com um emulador ou celular **Android 8.0+**.

O `google-services.json` já está no projeto. Problemas comuns e detalhes estão na [Parte 2 do guia](docs/COMO-USAR.md#parte-2-rodando-o-projeto).

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Kotlin 2.0 |
| Interface | Jetpack Compose + Material 3 |
| Navegação | Navigation Compose |
| Login | Firebase Authentication (e-mail e senha, com confirmação) |
| Banco | Cloud Firestore, em São Paulo, com cache offline |
| Segundo plano | WorkManager (notificações sem servidor) |
| Preferências locais | DataStore |

## 🛡️ Privacidade

- Consentimento específico para dado sensível (autodeclaração), que pode ser retirado em **Meus dados**.
- Cada mãe só lê e edita os próprios dados; as regras rodam no servidor, no repositório [nana-api](https://github.com/peonia-nana/nana-api).
- Notificações não mostram o conteúdo das mensagens na tela bloqueada.
- A foto de perfil fica só no celular.

## 🗂️ Estrutura

```
app/src/main/java/com/peonia/nana/
├── data/            Firebase e regras de negócio
├── notificacoes/    canais e agendamento dos avisos
└── ui/              telas, por área (acesso, cadastro, inicio, diario,
                     direitos, apoio, perfil...)
```

## 👩🏾‍💻 Equipe

<table>
  <tr>
    <td align="center"><a href="https://github.com/annabrs"><img src="https://github.com/annabrs.png?size=120" width="80" alt="AnnaBia" /><br /><b>AnnaBia</b></a></td>
    <td align="center"><a href="https://github.com/JoyceOlivSantos"><img src="https://github.com/JoyceOlivSantos.png?size=120" width="80" alt="Joyce" /><br /><b>Joyce Oliveira</b></a></td>
    <td align="center"><a href="https://github.com/joaovitor917"><img src="https://github.com/joaovitor917.png?size=120" width="80" alt="João Vitor" /><br /><b>João Vitor</b></a></td>
  </tr>
</table>

<div align="center">
<sub>Equipe Peônia · Instituto PROA · Feito com 💜 para quem acolhe.</sub>
</div>
