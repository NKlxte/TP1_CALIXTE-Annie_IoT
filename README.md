# TP : Configuration sécurisée MQTT avec TLS (OpenSSL & Mosquitto)

## Objectif

Mettre en place une communication sécurisée entre un client IoT et un broker MQTT en utilisant TLS, incluant :

* Génération d’une Autorité de Certification (CA)
* Création et signature de certificats
* Configuration sécurisée de Mosquitto
* Tests de sécurité

---

## 1. Préparation de l’environnement

```bash
mkdir -p ~/IoT/formation-Jour2/{certs,csr}
cd ~/IoT/formation-Jour2
chmod 700 certs csr
```

---

## 2. Création de la CA (Autorité de Certification)

```bash
openssl genrsa -out ca.key 2048

openssl req -new -x509 -key ca.key -out ca.crt -days 3650 \
-subj "/C=fr/ST=ile-de-france/L=paris/O=IB/OU=IB-Data/CN=MQTT-CA"
```

---

## 3. Génération des clés et CSR

```bash
openssl genrsa -out broker.key 2048
openssl genrsa -out client.key 2048

openssl req -new -key broker.key -out broker.csr \
-subj "/C=FR/ST=Ile-de-France/L=Paris/O=IB/OU=IB-Data/CN=MQTT-test"

openssl req -new -key client.key -out client.csr \
-subj "/C=FR/ST=Ile-de-France/L=Paris/O=IB/OU=IB-Data/CN=iot-client-iba"
```

---

## 4. Signature des certificats

```bash
openssl x509 -req -in broker.csr -CA ca.crt -CAkey ca.key \
-CAcreateserial -out broker.crt -days 365

openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key \
-CAcreateserial -out client.crt -days 365
```

---

## 5. Vérification des certificats

```bash
openssl x509 -in broker.crt -text -noout | grep "MQTT-test"
openssl x509 -in client.crt -text -noout | grep "iba"
openssl x509 -in ca.crt -text -noout | grep "MQTT-CA"
```

---

## 6. Sécurisation des fichiers

```bash
chmod 600 *.key
chmod 644 *.crt *.csr
```

---

## 7. Installation et configuration de Mosquitto

### Installation

```bash
apt install mosquitto mosquitto-clients -y
```

### Copie des certificats

```bash
mkdir -p /etc/mosquitto/certs

cp /home/user/IoT/formation-Jour2/*.crt /etc/mosquitto/certs/
cp /home/user/IoT/formation-Jour2/*.key /etc/mosquitto/certs/
```

---

## Problème rencontré n°1 : erreur de chemin

Lors de l’utilisation de `~` en mode root, le chemin pointait vers `/root` au lieu de `/home/user`.

Solution : utiliser le chemin absolu `/home/user/...`.

---

## Correction des permissions

```bash
chown -R mosquitto:mosquitto /etc/mosquitto/certs
chmod 755 /etc/mosquitto/certs
chmod 644 /etc/mosquitto/certs/*.crt
chmod 600 /etc/mosquitto/certs/*.key
```

Problème identifié : Mosquitto ne pouvait pas accéder aux certificats.

---

## 8. Configuration TLS Mosquitto

```bash
nano /etc/mosquitto/conf.d/secure.conf
```

```conf
listener 8883 0.0.0.0

cafile /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/broker.crt
keyfile /etc/mosquitto/certs/broker.key

allow_anonymous true
```

---

## Problème rencontré n°2 : échec du démarrage du service

Symptôme :

```
mosquitto.service failed
```

Causes identifiées :

* Permissions incorrectes
* Accès refusé aux certificats
* Configuration TLS stricte

Solution :

* Correction des permissions
* Vérification des chemins
* Ajustement de la configuration Mosquitto

---

## 9. Redémarrage du service

```bash
systemctl restart mosquitto
systemctl status mosquitto
```

Résultat attendu :

```
active (running)
```

---

## 10. Tests de sécurité

### Test avec certificat (succès)

```bash
mosquitto_pub -h localhost -p 8883 \
--cafile ca.crt \
-t "test/secured" -m "TLS OK"
```

Résultat : connexion réussie.

---

### Test sans certificat (échec)

```bash
mosquitto_pub -h localhost -p 8883 \
-t test -m "nope"
```

Résultat :

```
Error: A TLS error occurred.
```

Cela confirme que la communication est sécurisée.

---

## Analyse des résultats

* TLS correctement configuré
* Communication chiffrée
* Connexions non sécurisées refusées

---

 Conclusion

Ce TP a permis de :

* Mettre en place une infrastructure PKI
* Générer et signer des certificats X.509
* Configurer un broker MQTT sécurisé
* Identifier et corriger des problèmes réels (permissions, configuration)

---

 Compétences acquises

* Utilisation d’OpenSSL
* Sécurisation MQTT avec TLS
* Gestion des permissions Linux
* Diagnostic et résolution d’erreurs système

---

 Remarque

Les erreurs rencontrées (permissions, chemins, configuration TLS) sont courantes en environnement réel et constituent une part essentielle de l’apprentissage en cybersécurité.
