# 69
def chiffre_cesar(message, n):
    resultat = ""
    for lettre in message:
        if lettre.isalpha():
            # Gestion majuscules/minuscules
            start = ord('A') if lettre.isupper() else ord('a')
            # Formule: (position + decalage) modulo 26
            nouvelle_lettre = chr((ord(lettre) - start + n) % 26 + start)
            resultat += nouvelle_lettre
        else:
            resultat += lettre
    return resultat
----------------------------------------------------------------------------------------------------------

def casser_cesar(message_chiffre):
    frequences = {}
    for lettre in message_chiffre:
        if lettre.isalpha():
            char = lettre.lower()
            frequences[char] = frequences.get(char, 0) + 1
    
    if not frequences:
        return message_chiffre

    # Trouver la lettre la plus fréquente
    lettre_max = max(frequences, key=frequences.get)
    
    # On suppose que lettre_max est 'e' (index 4 en partant de 0 pour 'a')
    # Décalage = position(lettre_max) - position('e')
    decalage_trouve = ord(lettre_max) - ord('e')
    
    # Pour déchiffrer, on applique l'inverse du décalage
    print(f"Décalage probable détecté : {decalage_trouve}")
    return chiffre_cesar(message_chiffre, -decalage_trouve)
--------------------------------------------------------------------------------------------------------------

from aes_cipher import AesCipher

def chiffrer_fichier_aes(nom_fichier, cle):
    # Lecture du fichier
    with open(nom_fichier, 'r', encoding='utf-8') as f:
        contenu = f.read()
    
    # Chiffrement
    cipher = AesCipher(cle)
    contenu_chiffre = cipher.encrypt(contenu)
    
    # Écriture du fichier chiffré
    with open(nom_fichier + ".enc", 'w', encoding='utf-8') as f:
        f.write(contenu_chiffre)
    print(f"Fichier {nom_fichier} chiffré.")
------------------------------------------------------------------------------------------------------------------------------

def dechiffrer_fichier_aes(nom_fichier_chiffre, cle):
    with open(nom_fichier_chiffre, 'r', encoding='utf-8') as f:
        contenu_chiffre = f.read()
        
    cipher = AesCipher(cle)
    contenu_clair = cipher.decrypt(contenu_chiffre)
    
    # On retire l'extension .enc pour sauvegarder
    nom_sortie = nom_fichier_chiffre.replace(".enc", "")
    with open(nom_sortie, 'w', encoding='utf-8') as f:
        f.write(contenu_clair)
    print(f"Fichier déchiffré.")
-----------------------------------------------------------------------------------------------------------

# À mettre dans script.py ou au début de main.py

def pgcd(a, b):
    """Fonction utilitaire pour trouver le PGCD"""
    while b:
        a, b = b, a % b
    return a
----------------------------------------------------------------------------------------------------------------------------

def chiffrer_lettre_rsa(lettre, e, n):
    """
    Transforme le caractère en code ASCII et applique la formule RSA: c = m^e mod n
    """
    m = ord(lettre) # Conversion char -> int
    c = pow(m, e, n) # Fonction python optimisée pour (m ** e) % n
    return c
---------------------------------------------------------------------------------------------------------------------------

def dechiffrer_lettre_rsa(nombre_chiffre, d, n):
    """
    Applique la formule inverse: m = c^d mod n
    """
    m = pow(int(nombre_chiffre), d, n)
    return chr(m) # Conversion int -> char
----------------------------------------------------------------------------------------------------------------------

import random

def generer_cles(p, q):
    if not (estPremier(p) and estPremier(q)):
        raise ValueError("p et q doivent être premiers")
    
    n = p * q
    phi = (p - 1) * (q - 1)
    
    # Choisir e tel que pgcd(e, phi) == 1
    e = random.randrange(1, phi)
    while pgcd(e, phi) != 1:
        e = random.randrange(1, phi)
        
    # Calculer d (inverse modulaire de e modulo phi)
    # Note: en prod on utilise l'algo d'Euclide étendu, ici pow(e, -1, phi) fonctionne en Python 3.8+
    d = pow(e, -1, phi)
    
    return ((e, n), (d, n))
-------------------------------------------------------------------------------------------------------------------------------

import hashlib

def hacher_message_sha256(message):
    # Encodage en bytes nécessaire avant le hachage
    bytes_message = message.encode('utf-8')
    hash_object = hashlib.sha256(bytes_message)
    return hash_object.hexdigest()
-------------------------------------------------------------------------------------------------------------------------------

from hamming_codec import encode, decode

def demo_hamming(bits_input):
    """
    bits_input: int ou string de bits (ex: '1101')
    """
    # Encodage
    # Note: hamming-codec attend souvent des entiers ou gère les bits spécifiquement
    # Voici une utilisation générique selon la doc standard du concept
    
    print(f"Message original: {bits_input}")
    
    # Exemple conceptuel avec la librairie (la syntaxe exacte dépend de la version installée)
    # data_encoded = encode(bits_input, 4, 3) # Exemple pour Hamming(7,4)
    # return data_encoded
    pass 
    # N.B: La librairie hamming-codec sur PyPi est très spécifique, 
    # vérifie bien la doc avec `help(hamming_codec)` une fois installée.
-------------------------------------------------------------------------------------------------------------------------------------------

