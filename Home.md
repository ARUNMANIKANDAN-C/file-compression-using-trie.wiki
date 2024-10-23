Welcome to the file-compression-using-trie wiki!

Trie Data Structure :

Huffman encoding :
- it is a lossless data compression algorithm 
- The idea is to assign variable-length codes to input characters, lengths of the assigned codes are based on the frequencies of corresponding characters.
- The variable-length cods assigned to input characters are Prefix Codes
Data information 
![[Pasted image 20241022181528.png]]
- he below image says the character and it frequency 
_**Steps to build Huffman Tree**_  
Input is an array of unique characters along with their frequency of occurrences and output is Huffman Tree. 

1. Create a leaf node for each unique character and build a min heap of all leaf nodes (Min Heap is used as a priority queue. The value of frequency field is used to compare two nodes in min heap. Initially, the least frequent character is at root)
2. Extract two nodes with the minimum frequency from the min heap.  
3. Create a new internal node with a frequency equal to the sum of the two nodes frequencies. Make the first extracted node as its left child and the other extracted node as its right child. Add this node to the min heap.
4. Repeat steps#2 and #3 until the heap contains only one node. The remaining node is the root node and the tree is complete.

complexity of Huffman tree :
- Time Complexity :  O(nlogn) 
- n - number of unique characters 
- Hint :
	- if there are n nodes, extractMin() is called 2*(n-1) times.
	- extractMin() takes O(logn) time as it called minHeapify(). So, overall complexity is O(nlogn)

Example:
![[Pasted image 20241022185512.png]]
This min heep using hufftree for the data
Here is code-word for Huffman tree 
![[Pasted image 20241022185505.png]]

trie structure