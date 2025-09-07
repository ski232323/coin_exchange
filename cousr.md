# Solidity
## Solidy obligatoire
```solidity
pragma solidity >=0.5.0 <0.6.0;
Contract nomducontrat{

}

```

## créer des variables
```solidity
uint nombre =0;
string nom ="Ulysse";

```
## Créer des objets
```
  struct Zombie {
        string name;
        uint dna;
    }
    // Objets dans un tableau
    Zombie[] public zombies;

```

## Créer des fonctions
```
// privée
 function _createZombie(string memory _name, uint _dna) private {
        zombies.push(Zombie(_name, _dna));
    }
// publique 
function createZombie(string memory _name, uint _dna) public {
        zombies.push(Zombie(_name, _dna));
    }
// publique lecture seule
function sayHello() public view returns (string memory) {}
// fonction indépendante 
function _multiply(uint a, uint b) private pure returns (uint) {
  return a * b;
}