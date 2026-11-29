# Requer Python + comando: pip install edge-tts
import asyncio
import base64
import json
import os
import edge_tts

VOZ = "pt-BR-ThalitaMultilingualNeural"  # Outras opções: pt-BR-FranciscaNeural, pt-BR-AntonioNeural
RITMO = "-14%"  # Mais lento e calmo

FALAS = {
    0: "Olá! Você já parou para pensar como o seu cérebro entende tudo o que acontece ao seu redor? Isso só é possível graças aos cinco sentidos! Prepare-se, porque agora vamos mergulhar por dentro do corpo humano!",
    1: "Número um: a Visão! Quando olhamos para algo, a luz entra pela pupila, atravessa a lente do olho e chega até a retina lá no fundo. Milhões de células transformam essa luz em sinais elétricos que viajam pelo nervo óptico direto até o cérebro.",
    2: "Número dois: a Audição! Quando alguém fala ou toca uma música, ondas sonoras invisíveis entram pelo canal auditivo, fazem o tímpano vibrar como um tambor e movimentam os três menores ossos do corpo, enviando o som até o cérebro.",
    3: "Número três: o Tato! Toda a nossa pele é coberta por sensores microscópicos. Quando tocamos em algo muito quente ou gelado, terminações nervosas disparam faíscas elétricas em alta velocidade pelos nervos até a nossa mente.",
    4: "Número quatro: o Olfato! Ao respirar perto de uma flor ou de uma comida gostosa, partículas aromáticas entram pelo nariz e ativam cílios especiais no topo da cavidade nasal, identificando milhares de cheiros diferentes.",
    5: "Número cinco: o Paladar! Na nossa língua existem milhares de papilas gustativas. Assim que mordemos um alimento, elas enviam mensagens imediatas avisando se o sabor é doce, salgado, azedo ou amargo.",
    6: "E é assim que visão, audição, tato, olfato e paladar trabalham juntos a cada segundo para conectar você com o mundo! Trabalho apresentado por Luis Felipe, turma 6º B, para a professora Maria Eugênia. Obrigado por assistir!"
}

async def main():
    os.makedirs("audios_mp3", exist_ok=True)
    vozes_dict = {}

    for idx, texto in FALAS.items():
        caminho = f"audios_mp3/cena{idx}.mp3"
        print(f"Gerando cena {idx}...")
        communicate = edge_tts.Communicate(texto, VOZ, rate=RITMO)
        await communicate.save(caminho)

        with open(caminho, "rb") as f:
            b64 = base64.b64encode(f.read()).decode("ascii")
            vozes_dict[str(idx)] = f"data:audio/mpeg;base64,{b64}"

    with open("vozes.js", "w", encoding="utf-8") as js_file:
        js_file.write("window.CUSTOM_VOICES = " + json.dumps(vozes_dict, ensure_ascii=False, indent=2) + ";\n")

    print("Pronto! Arquivo vozes.js criado na pasta. Agora abra o index.html!")

if __name__ == "__main__":
    asyncio.run(main())
