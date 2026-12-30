# projet_SMA_AA
Système multi-agents d’apprentissage adaptatif : fusion de signaux d’engagement, orchestration par un LLM et contrôle des décisions par un agent garde-fou

On souhaite développer un système multi-agant, qui permet d’observer un étudiant et suivre son engagement avec le cours en ligne afin d’adapter l'enseignement. La chaine de traitement commence par :
1.	Capter des données sur l’apprenant à travers des signaux :
  
	  •	Visual (direction du regard, posture, grimace, gestes…)

  
	  •	Textuel (messages, questions, reponses)

  
	  •	Comportemental (clicks, navigation, rythme …) 
  
3.	Fusionner ces signaux en un résumé structuré
4.	Proposer une décision avec un LLM
5.	Contrôler cette proposition avec un agent garde-fou, qui l'accepte, la modifie ou la bloque avant qu'elle soit appliquée.

## Architecture proposée
<img width="2880" height="1400" alt="Main" src="https://github.com/user-attachments/assets/19ecf127-aa24-4569-9e7a-9638416da8ca" />

## Base de données trouvées   
DAiSEE: 9068 extraits vidéo de 112 utilisateurs, annotés notamment pour l'engagement, frustration et l'ennui.
