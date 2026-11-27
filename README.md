# Exp-11--Record-IMPLEMENTATION-OF-HUFFMAN-CODING

## Aim:

To implement Huffman coding to compress the data using Python.

## Software Required:

* Anaconda - Python 3.7

## Algorithm:

## Step1:

Get the input string.

## Step2:

Create tree nodes.

## Step3:

Main function to implement huffman coding.

## Step4:

calculate frequency of occurence.

## Step5:

print the characters and its huffmancode.

## Program: 

## Developed By: SAI PRAVEEN C

## Register Number: 212225230239


## Code:

```
input_string = "SAI PRAVEEN C" 
```

```
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
```

```
nodes = [[char, freq] for char, freq in frequency.items()]
```

```
while len(nodes) > 1:
    nodes = sorted(nodes, key=lambda x: x[1])
    left = nodes.pop(0)
    right = nodes.pop(0)
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)
huffman_tree = nodes[0]
```

```
huffman_codes = {}
def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  
        huffman_codes[tree[0]] = code
    else: 
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")
generate_codes(huffman_tree)
```

```
print("Character | SAI PRAVEEN C")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

## Output:

### Print the characters and its huffmancode:

<img width="242" height="230" alt="image" src="https://github.com/user-attachments/assets/81330575-62b5-4868-9b57-d536d5a7c663" />


## Result:

Thus the huffman coding was implemented to compress the data using python programming.
