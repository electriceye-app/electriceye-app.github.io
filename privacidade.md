---
layout: default
title: Política de Privacidade do Electric Eye
permalink: /privacidade/
---

# Política de Privacidade do Electric Eye

Última atualização em 30 de novembro de 2026.

O Electric Eye é desenvolvido por Fabrício Vieira Sanfelice, sob o nome de projeto TradeVSan.

Contato para assuntos de privacidade — suportetradevsan@gmail.com

Esta política explica o tratamento de dados pelo aplicativo Android Electric Eye e pela página que hospeda este documento.

## Finalidade do aplicativo

O Electric Eye oferece instrumentos de observação e educação sobre grandezas físicas ambientais, utilizando sensores disponíveis no aparelho, estimativas e consultas a fontes públicas de dados ambientais.

As informações apresentadas destinam-se à interpretação técnica das condições físicas observadas, considerando a disponibilidade e as limitações dos sensores e das fontes consultadas.

## Sensores e permissões

O aplicativo solicita permissões conforme os recursos utilizados. Você pode gerenciá-las nas configurações do Android. A recusa ou revogação pode limitar os recursos correspondentes.

- Câmera — permite exibir a imagem do ambiente no modo de visualização com sobreposições técnicas. O processamento dessa visualização ocorre no aparelho.
- Microfone — permite calcular níveis e características do som ambiente em tempo real. O processamento acústico ocorre na memória do aparelho.
- Localização — permite obter informações ambientais relacionadas à região e acessar determinadas informações de redes sem fio, conforme as exigências do Android.
- Wi-Fi, Bluetooth e dispositivos próximos — permitem observar informações técnicas dos sinais disponíveis nas proximidades e produzir estimativas de radiofrequência.
- Outros sensores — leituras como campo magnético, movimento, pressão e luminosidade são utilizadas conforme a disponibilidade do aparelho.

## Localização e consultas ambientais

O envio da localização do aparelho para consultas ambientais começa desativado. Nessa condição, o aplicativo utiliza coordenadas fixas de referência de São Paulo, SP.

Ao ativar a opção “Privacidade da Consulta Solar & Geiger”, você autoriza o uso de coordenadas aproximadas nas consultas aos serviços Open-Meteo e Safecast. As coordenadas são arredondadas para duas casas decimais antes do envio. Essa aproximação reduz a precisão, mas ainda pode indicar sua região.

O histórico local de eventos pode conter coordenadas disponíveis no momento do registro. Essas coordenadas também podem aparecer nos relatórios que você gerar ou nas ações de abertura de mapas.

## Serviços externos

O aplicativo utiliza os seguintes serviços para oferecer seus recursos.

- Open-Meteo — fornece dados ambientais, incluindo informações solares e de qualidade do ar. Recebe as coordenadas de referência ou as coordenadas aproximadas autorizadas.
- Safecast — fornece medições públicas de radiação ambiental. Recebe as coordenadas de referência ou as coordenadas aproximadas autorizadas.
- NOAA Space Weather Prediction Center — fornece informações públicas sobre atividade solar e condições geomagnéticas.
- Google Gemini — processa solicitações de interpretação técnica quando você aciona os recursos de inteligência artificial.

As conexões permitem que os provedores recebam informações técnicas de rede, incluindo endereço IP. Cada provedor trata os dados recebidos conforme seus termos e políticas.

## Inteligência artificial

Quando você solicita uma análise ou seleciona um tópico técnico predefinido, o aplicativo envia ao Google Gemini um resumo textual das leituras e estimativas ambientais relevantes. Uma análise também pode incluir tipo, nível e valor de até cinco eventos recentes.

O tratamento das solicitações e respostas pelo Google depende das condições do serviço utilizado. Nos serviços gratuitos, os termos do Gemini preveem uso de conteúdo para melhoria dos produtos e possível revisão humana. Nos serviços pagos, aplicam-se regras específicas de tratamento e retenção.

Se você configurar uma chave de API própria, o aplicativo utiliza armazenamento local criptografado para protegê-la e a apresenta ao serviço Google para autenticar as solicitações.

Termos do Gemini API — https://ai.google.dev/gemini-api/terms

Política de Privacidade do Google — https://policies.google.com/privacy

## Armazenamento e conservação

As preferências e o histórico de eventos são mantidos no armazenamento privado do aplicativo.

O histórico mantém até 100 registros recentes e pode conter medições, classificações técnicas, horários e coordenadas. Os registros permanecem até sua exclusão ou substituição por registros mais recentes, conforme o limite do histórico.

As regras de backup do aplicativo excluem o histórico de eventos e as preferências que armazenam a configuração da chave de IA do backup em nuvem e da transferência entre dispositivos. Outras preferências podem acompanhar os mecanismos de backup do Android.

Arquivos temporários de relatórios podem permanecer no cache até sua remoção pelo aplicativo ou pelo sistema.

## Exportação e compartilhamento

Você pode gerar relatórios e escolher compartilhá-los com outros aplicativos ou destinatários.

Esses arquivos podem conter leituras ambientais, datas, horários e coordenadas associadas aos eventos. Revise seu conteúdo antes de compartilhar.

Após o envio ou salvamento em outro serviço, as cópias ficam sujeitas aos controles e às políticas do destinatário escolhido.

## Controles e exclusão

Você pode utilizar os controles disponíveis para desativar o envio de localização aproximada, limpar o histórico de eventos e remover a chave de API personalizada.

As configurações do Android permitem revogar permissões e apagar os dados locais do aplicativo. A desinstalação também remove o armazenamento privado associado à instalação.

Apagar os dados locais preserva as cópias que você já exportou ou compartilhou. A exclusão dessas cópias deve ser feita no local em que foram salvas.

Os provedores externos possuem suas próprias regras de conservação e exclusão dos dados que recebem.

## Segurança

O aplicativo utiliza o armazenamento privado do Android, criptografia para a chave de API personalizada e conexões HTTPS nas integrações externas descritas nesta política.

O tratamento dos dados fica limitado às finalidades dos recursos utilizados e às escolhas de compartilhamento realizadas pelo usuário.

## Contato e solicitações

Para esclarecer o tratamento de dados ou solicitar o exercício dos direitos aplicáveis, entre em contato pelo e-mail suportetradevsan@gmail.com.

Envie apenas as informações necessárias para explicar sua solicitação. Nunca envie senhas ou chaves de API.

## Privacidade desta página

Esta página é hospedada no GitHub Pages. Ao acessá-la, o GitHub registra o endereço IP do visitante para fins de segurança, conforme sua documentação e sua Política de Privacidade.

Política de Privacidade do GitHub — https://docs.github.com/pt/site-policy/privacy-policies/github-general-privacy-statement

## Atualizações

Esta política poderá ser revisada para refletir mudanças nas funcionalidades ou no tratamento de dados. A data da revisão será informada no início do documento.
