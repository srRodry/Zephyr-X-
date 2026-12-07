# Zephyr X+ • integração de pesquisa

O ponto de partida é Zephyr-X- (Xenolith), `d315f3d5`. A versão de referência
do Xendroid+ é a tag `v0.5.0`, commit `55120644`, publicada com o APK
`XenDroid-v202-55120644`. O Zephyr Mobile é fonte de correções selecionadas,
não a base do aplicativo. O ponto de comparação mais recente da sua linhagem
Army é `research/xenolith-refinements` em `60b54ef9`; a outra linhagem de
otimizações consultada é `research/optimization-round3` em `e98e3b49`.

## O que foi integrado

- O histórico público de Xendroid+ é pai da fusão. Integração da fila Vulkan
  assíncrona, ZeroFG, temporização de apresentação, salvamento XSAV v3,
  dependências de JIT ARM64, melhorias de compatibilidade e configurações.
  Mantidos os atalhos da base Xenolith, o carregamento de drivers e o pacote
  separado `com.pixelcode.zephyr.xplus`. A namespace JNI continua
  `xendroid.compose`. Não usa as chaves, atualizador ou release feed dos outros
  aplicativos.
- Army of Two: The Devil's Cartel (`454109AB`): recuperação de objetos da
  sessão, escolha de armazenamento e ordinal XAM de inicialização; correções
  de sincronização de arquivos/eventos; preservação de draws em compilação,
  formatos inteiros de resolve, readback UMA seletivo, sincronização da
  exposição pequena, tratamento não finito de 7e3 e precisão de máscara de
  partículas. O perfil aplica o substituto de SSAO só na assinatura de
  superfície do jogo; é um contorno visual, não uma reconstrução do efeito.
- Coerência Vulkan: aguardam-se as exportações que tocam a faixa pedida e
  quatro submissões antecipadas no máximo por quadro; os caminhos de segurança
  e eventuais esperas completas continuam disponíveis. Leitura direta do cache
  Vulkan e permutação ARM64 de tabela única para entradas iguais, mantendo o
  fast path ZIP da base.
- O lote ARM64 de 64 bytes para reinício de primitivas, ADPF deduplicado,
  ThermalWatch e o stub XAudio sem yield já têm equivalentes na base/versão
  atual. Não foram duplicados. O cap global de 20 FPS do Mobile e a sonda
  experimental `occlusion_query=fake` não foram impostos. O perfil do Army
  original (`454107F8`) não é o perfil de The Devil's Cartel.
- Mantidos por ora o layout Xenolith e o diagnóstico da versão 0.5.0. As
  variantes de shader FSI adicionais, o refresh de uploads antigos e o
  perfil de compilação específico para SM8475 não substituem caminhos mais
  novos sem teste A/B. Não é uma cópia literal de todos os commits do Mobile.

## Validação no Edge 30 Ultra

Compare a mesma missão/rota por 10 minutos, começando em temperatura próxima.
Fixe resolução, driver e limite de FPS, desligue geração de quadros na medição
base e confirme o driver realmente carregado no log. Verifique a abertura,
missão, áreas internas, sombras, fumaça e flicker. Compare FPS real, 1% baixo,
picos de tempo de quadro e temperatura, não apenas a média. Depois, em rodadas
separadas, compare driver do sistema e Turnip e teste ZeroFG contando os quadros
gerados separadamente. Use salvar/carregar e voltar do menu como verificações
de estabilidade. Não há promessa de 30 FPS sem esse teste em hardware.

Créditos: Xenolith (dfdx047), Xendroid+ (phforner0 e colaboradores),
Zephyr Mobile (Pixel Code), Xenia e dependências com seus avisos originais.
