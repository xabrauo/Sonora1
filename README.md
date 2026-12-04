# SONORA — Etapa 1

Reprodutor musical Android em **React Native + Expo (SDK 58) + JavaScript**, com o motor de áudio `expo-audio`.
Visual padrão: preto profundo com roxo neon e violeta. Tudo é personalizável: tema, cada cor, fonte, tamanho do texto, cantos, brilho e animações.

---

## 1. Como montar e rodar

Requisitos: Node 20+, conta Expo (gratuita) e `npm i -g eas-cli`.

```bash
bash setup.sh            # cria o projeto Expo, instala as libs compatíveis e copia o código
cd sonora-app
npx eas login
npx eas build -p android --profile development   # gera e instala o app de desenvolvimento
npx expo start --dev-client                      # carrega o código no celular
```

> **Por que não o Expo Go?** O Expo Go não tem acesso completo à biblioteca de mídia no Android 13+, nem aos controles de segundo plano.
> O app de desenvolvimento (`expo-dev-client`) inclui os módulos nativos e as permissões do `app.json`.

**Gerar o APK final:**
```bash
npx eas build -p android --profile preview      # APK para instalar direto no celular
npx eas build -p android --profile production   # AAB para a Google Play
```

### Compatibilidade das bibliotecas
O `setup.sh` usa `npx expo install`, que escolhe a versão de cada pacote compatível com o SDK do projeto. Em seguida roda `npx expo-doctor`, que valida dependências e configuração.
As APIs usadas no código (expo-audio, expo-media-library/legacy, expo-file-system) foram conferidas na documentação do SDK 58.
Todos os arquivos passaram por verificação de sintaxe, de imports e de identificadores não declarados (análise com o compilador TypeScript).
Ainda não houve execução em aparelho: faça o primeiro teste com o build de desenvolvimento.

---

## 2. O que funciona nesta versão

| Recurso | Como foi implementado |
|---|---|
| Detectar músicas do celular | MediaStore via `expo-media-library/legacy`, paginado; permissão somente de áudio (`READ_MEDIA_AUDIO`) |
| Capas, título, artista e álbum reais | Leitor próprio de tags **ID3v2.3/2.4** (MP3) e **Vorbis/PICTURE** (FLAC); capas salvas no app |
| Importar arquivos | Seletor do sistema, com cópia para o armazenamento privado do app (funciona offline e independe da origem) |
| Reprodução offline | Tudo é local: nenhum recurso usa a internet |
| Fila, aleatório, repetir (tudo/uma) | Fila própria em JS, com "tocar a seguir", "adicionar à fila" e remoção de itens |
| Segundo plano e tela bloqueada | `shouldPlayInBackground` + `setActiveForLockScreen` (capa, título, play/pause, avançar/voltar 10 s) |
| Retomar de onde parou | Fila, faixa e posição salvas; ao abrir, o app carrega sem tocar sozinho |
| Playlists | Criar, renomear, excluir, adicionar várias faixas, remover e reordenar |
| Favoritos | Coração no player, no menu da faixa e na aba Favoritos |
| Busca | Título, artista, álbum, nome do arquivo e playlists; ignora acentos e maiúsculas |
| Letras LRC | Carregue um `.lrc` (sincronizada, com rolagem e toque para pular) ou `.txt` (estática) para cada música |
| Visualizador | Espectro real: amostras PCM do `expo-audio`, FFT própria e 28 barras (estilos barras ou espelhado) |
| Capas animadas | Disco girando, pulsar ou parada; transição a cada troca de faixa |
| Temas e personalização | 7 temas prontos, 5 cores editáveis (hex ou paleta), 4 fontes, tamanho do texto, cantos, brilho neon |
| Perfil | Nome, foto, tempo ouvido, reproduções, contagens e as 5 mais tocadas |

## 3. Limitações reais (e o plano para cada uma)

- **Equalizador: ainda não existe nesta versão, e não há botão para ele.** O `expo-audio` não oferece EQ. Na Etapa 2 será criado um módulo nativo local (Expo Modules, em Kotlin) usando `android.media.audiofx.Equalizer`, com bandas, presets e graves.
- **Botões próxima/anterior na notificação:** o `expo-audio` só expõe avançar e voltar 10 s para um player único. O `AudioPlaylist`, que tem esses botões, não suporta o visualizador. Esse ponto entra no mesmo módulo nativo da Etapa 2.
- **Visualizador pede permissão de microfone:** é uma exigência do Android para analisar qualquer áudio. O recurso vem desligado e só é ativado nos Ajustes. Nada é gravado.
- **Tags de M4A/OGG/WAV:** esses arquivos mostram o título a partir do nome do arquivo. O leitor de tags cobre MP3 e FLAC.
- **Letra automática ao lado do arquivo:** o Android não permite ler `.lrc` de outras pastas apenas com a permissão de áudio. Por isso a letra é escolhida uma vez por música e fica salva.

## 4. Próximas etapas

1. **Etapa 2:** módulo nativo com equalizador (bandas e presets) e botões próxima/anterior na notificação.
2. **Etapa 3:** álbuns e artistas, letras embutidas (ID3 USLT), timer de sono, crossfade, tags M4A.
3. **Etapa 4:** backup e restauração das playlists, widgets e polimento de desempenho para bibliotecas grandes.

---

## 5. Arquivo por arquivo

### Configuração (raiz)
| Arquivo | Linguagem | Função |
|---|---|---|
| `app.json` | JSON | Configuração Expo: nome, pacote `com.sonora.player`, ícones, splash, permissões Android (`READ_MEDIA_AUDIO`, notificações) e bloqueio das permissões de foto e vídeo. Também configura os plugins `expo-audio` (segundo plano e microfone do visualizador) e `expo-media-library` (somente áudio). |
| `eas.json` | JSON | Perfis do EAS Build: `development` (dev client em APK), `preview` (APK instalável) e `production` (AAB para a Play Store). |
| `setup.sh` | Bash | Cria o projeto Expo, instala as dependências compatíveis, copia o código, define o ponto de entrada `expo-router/entry` e roda o `expo-doctor`. |
| `assets/*.png` | PNG | Ícone, ícone adaptativo, splash e favicon na identidade neon. |

### `app/` — telas (Expo Router: cada arquivo é uma rota)
| Arquivo | Linguagem | Função |
|---|---|---|
| `_layout.js` | JavaScript (JSX) | Raiz: carrega as fontes, segura a splash até as preferências carregarem, empilha os provedores (Ajustes → Biblioteca → Coleções → Player) e define a navegação com o tema aplicado. |
| `(tabs)/_layout.js` | JavaScript (JSX) | Define as 5 abas e usa a barra personalizada com o mini player. |
| `(tabs)/index.js` | JavaScript (JSX) | **Biblioteca:** lista, ordenação, tocar tudo/aleatório, importar, reescanear, progresso da varredura e cartão de permissão. |
| `(tabs)/search.js` | JavaScript (JSX) | **Busca** em músicas e playlists. |
| `(tabs)/playlists.js` | JavaScript (JSX) | Grade de **playlists** com criação. |
| `(tabs)/favorites.js` | JavaScript (JSX) | **Favoritos** com tocar/aleatório e desfavoritar. |
| `(tabs)/profile.js` | JavaScript (JSX) | **Perfil:** foto, nome, estatísticas, mais tocadas e zerar estatísticas. |
| `player.js` | JavaScript (JSX) | **Player em tela cheia:** capa animada, visualizador, letra, barra de progresso, controles, fila, favoritar e adicionar à playlist. |
| `playlist/[id].js` | JavaScript (JSX) | **Detalhe da playlist:** tocar, adicionar, reordenar, remover, renomear e excluir. |
| `settings.js` | JavaScript (JSX) | **Personalização:** temas, cores, fonte, tamanho, cantos, brilho, animação da capa, visualizador e filtro de áudios curtos. |

### `src/theme/` — aparência
| Arquivo | Linguagem | Função |
|---|---|---|
| `presets.js` | JavaScript | Temas prontos, fontes disponíveis, paleta rápida e ajustes padrão (roxo neon). |
| `colors.js` | JavaScript | Validação de hex, transparência (rgba) e detecção de fundo claro ou escuro. |
| `SettingsContext.js` | JavaScript (JSX) | Estado persistido das preferências e o objeto `theme` derivado (cores, fontes, raio e brilho) usado em todo o app. |

### `src/store/` e `src/player/` — estado
| Arquivo | Linguagem | Função |
|---|---|---|
| `store/LibraryContext.js` | JavaScript (JSX) | Biblioteca: permissão, varredura, importação, exclusão e cache de tags e capas lidas em segundo plano. Também detecta quando a permissão é liberada nas configurações. |
| `store/CollectionsContext.js` | JavaScript (JSX) | Favoritos, playlists (todo o CRUD), estatísticas de escuta e perfil. |
| `player/PlayerContext.js` | JavaScript (JSX) | Motor de reprodução: um `AudioPlayer`, fila, aleatório, repetição, fim de faixa, tela bloqueada, notificação, tempo ouvido e retomada. Separa "ações" de "status em tempo real" para evitar re-renderizações. |

### `src/services/` — acesso a dados e arquivos
| Arquivo | Linguagem | Função |
|---|---|---|
| `storage.js` | JavaScript | Leitura e gravação JSON no AsyncStorage, com chaves centralizadas. |
| `mediaScanner.js` | JavaScript | Permissão de áudio e varredura paginada do MediaStore. |
| `importer.js` | JavaScript | Importação de áudios, escolha de foto do perfil e de arquivos de letra; exclusão segura. |
| `tags.js` | JavaScript | Parser binário de ID3v2 e FLAC; salva as capas em `documents/covers`. |
| `lyrics.js` | JavaScript | Parser LRC (`[offset]`, múltiplos tempos, LRC estendido), busca da linha ativa e armazenamento por música. |

### `src/components/` — interface
| Arquivo | Linguagem | Função |
|---|---|---|
| `ui.js` | JavaScript (JSX) | Primitivos temáveis: `T` (texto), `Screen`, `Button`, `IconButton`, `Chip`, `Card`, `SectionTitle`, `EmptyState`. |
| `Cover.js` | JavaScript (JSX) | Capa real ou arte em degradê gerada a partir das cores do tema. |
| `TrackRow.js` | JavaScript (JSX) | Linha de música reutilizável (com indicador de "tocando"). |
| `MiniPlayer.js` | JavaScript (JSX) | Mini player acima das abas. |
| `TabBar.js` | JavaScript (JSX) | Barra de abas personalizada. |
| `SeekBar.js` | JavaScript (JSX) | Barra de progresso arrastável. |
| `Visualizer.js` | JavaScript (JSX) | Barras do espectro em tempo real, com queda suave ao pausar. |
| `LyricsView.js` | JavaScript (JSX) | Exibição, rolagem sincronizada, carregamento, troca e remoção de letras. |
| `Sheet.js` | JavaScript (JSX) | Painel inferior genérico. |
| `PromptModal.js` | JavaScript (JSX) | Caixa de texto (nomes de playlist e de perfil). |
| `PlaylistPickerModal.js` | JavaScript (JSX) | Escolher ou criar uma playlist para adicionar faixas. |
| `AddTracksModal.js` | JavaScript (JSX) | Seleção múltipla com filtro. |
| `QueueModal.js` | JavaScript (JSX) | Fila de reprodução. |
| `TrackActions.js` | JavaScript (JSX) | Menu da música: tocar a seguir, fila, playlist, favorito e excluir (somente importadas). |
| `PermissionCard.js` | JavaScript (JSX) | Explica e solicita a permissão; abre as configurações se ela foi negada de vez. |

### `src/utils/`
| Arquivo | Linguagem | Função |
|---|---|---|
| `format.js` | JavaScript | Tempo, busca sem acento, nome de arquivo para artista e título, ordenação e embaralhamento. |
| `fft.js` | JavaScript | FFT radix-2 com janela de Hann e agrupamento em bandas logarítmicas. |
| `toast.js` | JavaScript | Mensagens curtas (Toast do Android). |
