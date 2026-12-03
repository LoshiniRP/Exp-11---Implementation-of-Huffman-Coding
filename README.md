# Huffman-Coding
## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
1. Anaconda - Python 3.7

## Algorithm:
### Step1:
<br>Read the input string from the user and calculate the frequency of occurrence of each unique character.


### Step2:
<br>Create leaf nodes for each character containing the character and its frequency, and store them in a list sorted in ascending order of frequency.

### Step3:
<br>Extract the two nodes with the smallest frequencies and combine them into a new internal parent node whose frequency equals the sum of the two child frequencies.

### Step4:
<br>Repeat Step 3 until only one root node remains, forming the complete Huffman Tree.

### Step5:
<br>Traverse the Huffman Tree from the root to each leaf node—assigning '0' for every left branch and '1' for every right branch—and print each character along with its generated Huffman code.

 
## Program:

``` Python
# Get the input String
string = input("Enter the string to compress: ")

# Create tree nodes
class NodeTree(object):
    def __init__(self, left=None, right=None):
        self.left = left
        self.right = right

    def children(self):
        return (self.left, self.right)

    def nodes(self):
        return (self.left, self.right)

    def __str__(self):
        return f"{self.left}_{self.right}"

# Main function to implement huffman coding
def huffman_code_tree(node, left=True, binString=''):
    if type(node) is str:
        return {node: binString}
    (l, r) = node.children()
    d = dict()
    d.update(huffman_code_tree(l, True, binString + '0'))
    d.update(huffman_code_tree(r, False, binString + '1'))
    return d

# Calculate frequency of occurrence
freq = {}
for c in string:
    if c in freq:
        freq[c] += 1
    else:
        freq[c] = 1

freq = sorted(freq.items(), key=lambda x: x[1], reverse=True)
nodes = freq

while len(nodes) > 1:
    (key1, c1) = nodes[-1]
    (key2, c2) = nodes[-2]
    nodes = nodes[:-2]
    node = NodeTree(key1, key2)
    nodes.append((node, c1 + c2))
    nodes = sorted(nodes, key=lambda x: x[1], reverse=True)

huffmanCode = huffman_code_tree(nodes[0][0])

# Print the characters and its huffmancode
print("\n Char | Huffman code ")
print("----------------------")
for (char, frequency) in freq:
    print(f" {char:<4} | {huffmanCode[char]}")
```

## Output:
<img width="333" height="132" alt="image" src="https://github.com/user-attachments/assets/ee5934f3-62ed-4971-8f0c-60aad5b8c126" />


## Result
Thus the huffman coding was implemented to compress the data using python programming.
