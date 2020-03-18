This page describe the concept of nodes in ENP
### Node
Node is basic elemenet of protocol.
Node is described by ENP_Node_t.
```C
// Узел конфигурации
typedef struct {
  const char *name;          // name of node
  uint16_t id;               // id of node
  uint16_t pid;              // parent id
  uint16_t varNum;           // number of variables
  const ENP_Attr_t *varAttr; // pointer to variables
  // pointer to function for read variable
  uint16_t (*VarGetVal)(uint16_t nodeid, uint16_t varid, void *value);
  // pointer to function for write variable
  uint16_t (*VarSetVal)(uint16_t nodeid, uint16_t varid, void *value);
  // pointer to function for get variable attribute
  uint16_t (*VarGetAttr)(uint16_t nodeid, uint16_t varid, char *name,
                         uint16_t *prop);
  // pointer to function for get node name
  uint16_t (*NodeGetName)(uint16_t nodeid, char *name);
} ENP_Node_t;

typedef struct {
  const char *name; // name of variable
  uint16_t prop;    // properties of variable
} ENP_Attr_t;
```
Thus, each node has methods for reading and writing variables. Stores pointers to properties and variable name.

Below is node creation example  

```C
static uint16_t ENP_ROOT_VarGet(uint16_t, uint16_t, void*);
static uint16_t ENP_ROOT_VarSet(uint16_t, uint16_t, void*);
static uint16_t ENP_ROOT_VarGetAttr(uint16_t, uint16_t, char*, uint16_t*);

static const ENP_Node_t rootNodeList[] = {
    {"Engine", NODE_ROOT, NODE_ROOT, NS_NODE_ROOT::VAR_NUM, 0, ENP_ROOT_VarGet,
     ENP_ROOT_VarSet, ENP_ROOT_VarGetAttr, ENP_NodeName},
};
```

### Node list
```C
enum NODE_LIST {
  NODE_ROOT,  // ROOT
  NODE_CAN,
  NODE_ENGINE,
  NODE_ENGINE_ECU,
  NODE_ENGINE_SETTINGS,
  NODE_SET_ID,
  NODE_LIST_LEN  // !!! Warning. Always check count
};
```
Here allocated array of pointers to enp nodes.
```C
const ENP_Node_t* pEnpNodeList[NODE_LIST_LEN];
```
You need initialize protocol invoke function ENP_Init.
```C
ENP_Init(pEnpNodeList, NODE_LIST_LEN);
```
After initialization you can add node in the list.
```C
ENP_InsertNode(rootNodeList, sizeof(rootNodeList) / sizeof(ENP_Node_t));
```