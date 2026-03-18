### AIM  
To create a Private Blockchain and to add nodes, create accounts, transfer Ether into it by creating 
and deploying Smart contract. 
### PROCEDURE  
1.Go to https //geth.ethereum.org/ and download the software for windows. While installing select 
both geth and development tools. 
2.To check whether the geth is installed ,run “geth” command in your command prompt. 
3.To create a Private Blockchain , we must create a genesis block. 
In your command prompt, create a directory go-ethereum. 

<img width="554" height="55" alt="image" src="https://github.com/user-attachments/assets/e54ec3ae-a599-4ef6-b3ee-dc9f2dedd96b" />

4.Create two nodes inside go-ethereum. 
<img width="557" height="59" alt="image" src="https://github.com/user-attachments/assets/2ab88cd1-1bc3-4f73-af70-0707fb8631d1" />

5.Open vs code using “code .” 
# To create account for two nodes  
6.Open terminal in vs code and change directory to node1. 
<img width="775" height="67" alt="image" src="https://github.com/user-attachments/assets/b5c0a8ff-215b-4db0-afdc-f08c278cb9c3" />

Save the public address and password of node1 in info.txt. 
 
7.Repeat the same procedures for node2 
<img width="778" height="97" alt="image" src="https://github.com/user-attachments/assets/0eb27e1a-bf24-45d8-b9bb-253288bb5553" />

Save the public address and password of node2 in info.txt. 
# To create a genesis block  
8.Create a file named “privateblock.json” inside go-ethereum. 
 Replace {Chain id } with your own chain id and check whether it exists or not using https 
//chainlist.org/ 
 Replace initial signer address and firstnode address with node1 address saved in info.txt. 
 And second node with node2 address saved in info.txt 
 Then replace balance as “3000000000000000000” for both nodes. 
 
 
# To configure both nodes using genesis block  
9.change directory to node1 in terminal and run this command. 
<img width="795" height="36" alt="image" src="https://github.com/user-attachments/assets/2a498156-b902-40ac-8bc6-bdaddd676b67" />

 
10.Split terminal and cd to node2 and run the same. 
11. Again split terminal and create bootnode. 
<img width="782" height="68" alt="image" src="https://github.com/user-attachments/assets/2b7649bf-8782-4e45-b9c7-49580d33a2f2" />

 
12. To generate key 
<img width="783" height="71" alt="image" src="https://github.com/user-attachments/assets/482991de-18b5-4276-98a5-05d162a2cd19" />
13. save the enode value in info.txt. 
14.Run node1 and node2 
<img width="780" height="312" alt="image" src="https://github.com/user-attachments/assets/9a88f037-b090-495b-8ca3-e241439dcf92" />

 

 
 Replace Node1 address in {signer address} and {address node1} and enode value with 
{your value} 
 {Network id} is your chain id given in privateblock.json. 
 Create password.txt undernode1 and node2 and enter the password in it. 
 Replace password.txt with { PASSWORD_FILE_NAME_EXTENSION }. 
15.Go to https //remix.ethereum.org/  and in left pane click deploy and run transactions icon. 
16.Change the environment to Custom-External HTTP Provider 
17.Click on file and under contract, create new file named “New.sol” 
18.Save the file and go to deploy tab and click deploy. 
19.Node1 has deployed and added to blockchain.
### PROGRAM
# Genesis file  privateblock.json 
~~~ 
{
 "config": {
  "chainId": 12345678,
  "homesteadBlock": 0,
  "eip150Block": 0,
  "eip155Block": 0,
  "eip158Block": 0,
  "byzantiumBlock": 0,
  "constantinopleBlock": 0,
  "petersburgBlock": 0,
  "istanbulBlock": 0,
  "berlinBlock": 0,
  "clique": {
   "period": 5,
   "epoch": 30000
  }
 },
 "difficulty": "1",
 "gasLimit": "8000000",
 "extradata": "0x000000000000000000000000000000000000000000000000000000000000000076F77A84273aeE471C8729c7Aa9F3A2cB512708F0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
 "alloc": {
  "0x76F77A84273aeE471C8729c7Aa9F3A2cB512708F": { "balance": "3000000000000000000000" },
  "0x08ac6577747D1dCC07Cc5a5C0cb5A7046a53eb37": { "balance": "3000000000000000000000" }
 }
}

~~~

 
# Smart Contract  New.sol
~~~
//SPDX-License-Identifier  MIT 
pragma solidity ^0.8.19; 
contract New{ 
string name; 
function setName(string memory _name) public { 
name= _name; 
} 
function getName() public view returns (string memory){ 
return name; 
} 
} 
 ~~~
OUTPUT  
# Deploying Transaction in Remix  
 
<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/a10a2708-0073-417f-96c5-a38aeb6ee1dd" />

 
# Contract Creation Output in Command Prompt  
 
 
 <img width="765" height="299" alt="image" src="https://github.com/user-attachments/assets/e5f5570c-6c3a-40e9-a058-e6b882ead970" />


 
RESULT  
Thus, the Private Blockchain is created, nodes are added with accounts, and Ether is transferred 
into it by creating and deploying Smart contract successfully.
