# Listar-Jogos
def valida_int(pergunta, min, max):
    x = int(input(pergunta))
    while((x < min) or (x > max)):
        x = int(input(pergunta))
    return x

def existeArquivo(nomeArquivo):
    try:
        a = open(nomeArquivo, 'rt')
        a.close()
    except FileNotFoundError:
        return False
    else:
        return True

def criarArquivo(nomeArquivo):
    try:
        a = open(nomeArquivo, 'wt+')
        a.close()
    except:
        print('Erro ao criar o arquivo!')
    else:
        print(f'Arquivo {nomeArquivo} criado com sucesso!\n')


def cadastrarJogo(nomeArquivo, nomeJogo, nomeVideogame):
    try:
        a = open(nomeArquivo, 'at')
    except:
        print('Erro ao abrir o arquivo!')
    else:
        a.write(f'{nomeJogo};{nomeVideogame}\n')
    finally:
        a.close()

def listarArquivo(nomeArquivo):
    try:
        a = open(nomeArquivo, 'rt')
    except:
        print('Erro ao abrir o arquivo!')
    else:
        print(a.read())
    finally:
        a.close()

#programa principal
arquivo = 'jogos.txt'
if existeArquivo(arquivo):
    print('Arquivo encontrado!')
else:
    print('Arquivo não eoncontrado')
    criarArquivo(arquivo)


while True:
    print('*MENU*')
    print('1 - CADASTRAR UM NOVO JOGO')
    print('2 - LISTAR NOVO ITEM')
    print('3 - SAIR')

    op = valida_int('Escolha a Opção desejada!', 1, 3)
    if (op == 1): #novo Item
        print('Opção de cadastrar novo jogo selecionada...\n')
        nomejogo = input('Digite o nome do jogo: ')
        nomeVideogame = input('Digite o nome do videogame: ')
        cadastrarJogo(arquivo, nomejogo, nomeVideogame)

    elif (op == 2): #listar item
        print('Opção de listar selecionada...\n')
        listarArquivo(arquivo)

    elif (op == 3): #sair
        print('Saindo do programa...')
        break
