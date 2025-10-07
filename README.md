# campus-event-planner-Liana-Liana

def adicionarEvento(listaEventos, nome, data, local, categoria):
    meuEvento = {
        "nome": nome,
        "data": data,
        "local": local,
        "categoria": categoria
    }
    listaEventos.append(meuEvento)
    print("Evento adicionado com sucesso!", meuEvento)


def listarEventos(listaEventos):
    for evento in listaEventos:
        print(f"Nome: {evento['nome']}, Data: {evento['data']}, Local: {evento['local']}, Categoria: {evento['categoria']}")


def eventopornome(listaEventos, nome):
    for evento in listaEventos:
        if evento['nome'] == nome:
            print(f"Nome: {evento['nome']}, Data: {evento['data']}, Local: {evento['local']}, Categoria: {evento['categoria']}")
            return
    print("Evento não encontrado!")


def deleteevento(listaEventos, nome):
    for evento in listaEventos:
        if evento['nome'] == nome:
            listaEventos.remove(evento)
            print("Evento deletado com sucesso!")
            return
    print("Evento não encontrado!")


def dataevento():
    data = input("Digite a data do evento (dd/mm/aaaa): ")
    return data


def validardata(data: str) -> bool:
    partes = data.split("/")
    if len(partes) != 3:
        return False

    dia = int(partes[0])
    mes = int(partes[1])
    ano = int(partes[2])

    if ano < 1:
        return False

    if mes < 1 or mes > 12:
        return False

    # limite de dias por mês (sem regra especial de fevereiro)
    if mes in [1, 3, 5, 7, 8, 10, 12]:
        max_dias = 31
    else:
        max_dias = 30

    return 1 <= dia <= max_dias
<img width="717" height="1093" alt="image" src="https://github.com/user-attachments/assets/7a7534a2-4f4a-419a-82fb-4a89fef5aded" />
