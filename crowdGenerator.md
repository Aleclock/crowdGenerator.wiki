# crowdGenerator

Lo script permette di creare una folla e di aggiungere delle animazioni casuali ad ogni componente.

![ui_crowdCreation](https://github.com/Aleclock/crowdGenerator/blob/master/img/ui_crowdCreation.png)
![ui_animation](https://github.com/Aleclock/crowdGenerator/blob/master/img/ui_animation.png)

L'interfaccia grafica, creata dalla funzione `createUI()`, è composta da due tab (*Crowd creation* e *Animation*). La prima permette di effettuare le seguenti operazioni:

* Caricare i materiali relativi al colore della pelle, capelli e abbigliamento;
* Caricare i modelli (stickman e capigliature);
* Impostare il numero di spettatori (numero di file e numero di posti per fila).

I pulsanti presenti nell'interfaccia grafica attivano i seguenti callback:

* `loadModelsCallback()`, permette di caricare i modelli;
* `deleteModelsCallback()`, permette di rimuovere i modelli già caricati;
* `loadMaterialsCallback()`, permette di caricare i materiali;
* `deleteMaterialsCallback`, permette di rimuovere i materiali già caricati;
* `applyCallback()`, permette di creare la folla in base ai valori impostati;
* `animWaveCallback()`, applica delle animazioni ad ogni elemento della folla; 
* `animExultanceCallback()`, applica delle animazioni casuali (tra quelle disponibili) ad ogni elemento della folla.

<br/>

Di seguito le parti più importanti dei callback `loadMaterialsCallback()`, `deleteMaterialsCallback` e `loadModelsCallback()`

~~~~python
def loadMaterialsCallback( *pArgs ):
        cmds.file("./src/material/SGmHair00_08.mb", type='mayaBinary', 
            i= True, renameAll= True, mergeNamespacesOnClash=True, namespace=":", 
            loadReferenceDepth= "all", importFrameRate= True, importTimeRange="override")
        [...]
~~~~

~~~~python
def deleteMaterialsCallback( *pArgs ):
    deleteElements("faceTexture*")
    [...]

def deleteElements(el):
    bodyList = cmds.ls(el)
    if len(bodyList)>0:
        cmds.delete(bodyList)
~~~~

<br/><br/>

# Load models and materials

~~~~python
def loadModelsCallback( *pArgs ):
    # Path variable
    folderPerson = r"./src"
    folderHair  = r"./src/hair"
    fileType = "mb"

    baseModel = cmds.getFileList(folder = folderPerson, filespec = "person_newModel.%s" % fileType)
    haircutModel = cmds.getFileList(folder = folderHair, filespec = "haircut*.%s" % fileType)
    
    # Delete existing models
    deleteModelsCallback()

    cmds.group( em=True, name='models' )

    importModels(haircutModel, folderHair,':')
    cmds.parent(cmds.ls("hair*"),'models')

    importModels(baseModel, folderPerson,'stickman')
    cmds.parent(cmds.ls("*:person*"),'models')

def importModels(model, folder, ns):    # ns: namespace
    transforms = []

    for item in model:
        fname = os.path.join(folder, item)
        objName, ext = os.path.splitext(os.path.basename(fname))
        # import each file
        imported_objects = cmds.file(fname, i=True, rnn=True, mergeNamespacesOnClash =False, namespace=ns, loadReferenceDepth='all', importFrameRate=True, type='mayaBinary') 
        transforms.append (cmds.ls(imported_objects, type='transform'))
~~~~

La funzione `loadModelsCallback()` recuperara tutti i file  *.mb* presenti nelle cartelle `./src` e `./src/hair`. Prima di importare i modelli, quelli presenti nella scena vengono rimossi attraverso il callback `deleteModelsCallback()`. La funzione `importModels()` carica, per ogni file .mb presente nel path, il file corrispondente grazie alla funzione `cmds.file()`. Infine tutti i modelli caricati vengono raggruppati.
In maniera analoga vengono caricati i materiali.

<br/><br/>

# Crowd creation

~~~~python
def applyCallback(nRowsField, nSeatsField, *pArgs):
    nRows = cmds.intField (nRowsField, query =  True, value = True)
    nSeats = cmds.intField (nSeatsField, query =  True, value = True)
    deleteElements("row_group*")
    #TODO capire perchè elimino i capelli
    deleteElements("hair_*")
    drawModels(nRows, nSeats)
~~~~

Il callback `applyCallback()` recupera i valori impostati dall'utente relativi al numero di stickman da creare e invoca la funzione `drawModels()`, la quale permette di effettuare le seguenti operazioni:
* duplicare il modello stickaman;
* impostare in maniera casuale i materiali dei vestiti, pelle e dei capelli;
* impostare in maniera casuale la capigliatura (*hairstyle*);
* traslare il modello.

~~~~python
def drawModels (nRows, nSeats):

    bodyList = cmds.ls("*:person")
    bodyName = bodyList[0] # Prende il primo elemento della lista transforms e il primo elemento dell'elemento

    hairList = cmds.ls("hairstyle*")
    count = 0
    for i in range (0,nRows):
        rowGroup = cmds.group(empty=True, name="row_group"+ str(i+1))
        for j in range (0,nSeats):
            body = cmds.duplicate (bodyName, name = "viewer_#", rr = True, un = True) [0]
            cmds.parent(body,rowGroup)
            
            mBody = getRandomElement(cmds.ls("SGmBody*"))
            setMaterial(rowGroup + ' | ' + body + '|body',mBody)
            
            mTrousers = getRandomElement(cmds.ls("SGmTrousers*"))
            setMaterial(rowGroup + ' | ' + body + '|body|l_leg', mTrousers)
            setMaterial(rowGroup + ' | ' + body + '|body|r_leg', mTrousers)

            mSkinFace = cmds.ls("SGmSkinFace*")
            mSkinFace = getRandomElement(mSkinFace)
            setMaterial(rowGroup + ' | ' + body + '|body|head', mSkinFace)
            uvMapskinFace(rowGroup,body)

            hairName = getRandomElement(hairList)
            hair = cmds.duplicate (hairName, name = "hair#") [0]
            cmds.parent(hair, rowGroup + ' | ' + body)
            
            cmds.select (rowGroup + ' | ' + body + '|body|head|hair')
            cmds.select (rowGroup + ' | ' + body + '|' + hair ,add = True)
            pm.runtime.ReplaceObjects(scale = False)

            mHair = cmds.ls("SGmHair*")
            mHair = getRandomElement(mHair)
            setMaterial(rowGroup + ' | ' + body + '|body|head|hair*' ,mHair)
            
            cmds.parentConstraint ("viewer_" + str(count+1) + "|joint_COG|joint_spine|joint_neck", rowGroup + ' | ' + body + '|body|head|hair*', maintainOffset = True, weight = True)

            selectRig('viewer_' + str(count+1))

            x = random.uniform(-0.5, 0.5) + (6 * j)
            y = 3 * i
            z = random.uniform(-0.5, 0.5) + (-3 * i)
            
            cmds.move(x,y,z, r = True)
            freezeIkTransformation('viewer_' + str(count+1))
            
            count = count + 1
        cmds.xform(rowGroup,centerPivots=True)
    
    cmds.hide('models') # Hide models
~~~~

La funzione `drawModels()` inizialmente determina l'elemento corrispondente al corpo dello stickman, ovvero quello con nome "*:person". In modo analogo determina la lista di modelli relativi alla capigliatura ("hairstyle*").
Siccome al momento la funzione permette di generare folle simili a quelle da stadio, si cicla sul numero di righe e sul numero di colonne. Viene creato un nuovo stickman duplicando il modello iniziale

~~~~python
body = cmds.duplicate (bodyName, name = "viewer_#", rr = True, un = True) [0]
~~~~

e poi vengono determinati in maniera casuale (funzione `getRandomElement()`)i materiali relativi alla maglia, pantaloni, pelle e capelli. La funzione `setMaterial()` seleziona l'elemento e imposta il materiale tramite funzione `set()`.

~~~~python
mTrousers = getRandomElement(cmds.ls("SGmTrousers*"))
setMaterial(rowGroup + ' | ' + body + '|body|l_leg', mTrousers) 

def setMaterial(path, material):
    cmds.select(path, r= True)
    cmds.sets(e=1, forceElement= material)
~~~~

I capelli del personaggio vengono sostituiti con uno dei modelli caricati (preso casualmente). Siccome è necessario che la nuova capigliatura segua il movimento della testa, si utilizza la funzione `parentConstraint()`, in modo da legare la nuova capigliatura con la parte dello scheletro corrispondente al collo (*joint_neck*).

La parte finale della funzione permette di traslare il modello. Prima di tutto viene selezionato il rig (`selectRig()`) in modo tale da poter spostare l'intero modello senza comportare problemi. Infatti selezionando *body* (e non il rig) la traslazione verrebbe trasmessa solo alla forma e non allo scheletro.
Tramite funzione `move()` viene effettauta una traslazione nelle tre dimensioni in base al valore corrente della fila e della colonna. Per rendere la forma della folla più realistica il vettore traslazione viene sporcato con una distribuzione gaussiana.
Infine la funzione `freezeIkTransformation()` permette di applicare il comando *Freeze Transformation* ad ogni IK handle dello stickman corrente. Questa operazione viene fatta in modo tale da importare in maniera corretta le animazioni.

<br/><br/>

# Insert animation