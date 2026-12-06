#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *left;
    struct node *right;
};
struct node *root = NULL;
struct node *createnode(int x)
{
    // printf("Createnode function called\n");
    struct node *newnode;
    newnode = (struct node *)malloc(sizeof(struct node));
    newnode->data = x;
    newnode->left = NULL;
    newnode->right = NULL;
    return newnode;
}
void traverse(struct node *root)
{
    if (root == NULL)
    {
        return;
    }

   printf("%d ", root->data);
    traverse(root->left); // order traversal
     
    traverse(root->right);
    
}
struct node *insertBST(struct node *root, int value)
{
    if (root == NULL)
    {
        return createnode(value);
    }
    if (root->data < value)
        root->right = insertBST(root->right, value);
    else if (root->data > value)
        root->left = insertBST(root->left, value);
    return root;
}
struct node *findMax(struct node *root)
{
    while (root->right != NULL)
    {
        root = root->right;
    }
    return root;
}
struct node *deleteBST(struct node *root, int value)
{
    if (root == NULL)
    {
        return root;
    }
    if (root->data < value)
    {
        root->right = deleteBST(root->right, value);
    }
    else if (root->data > value)
    {
        root->left = deleteBST(root->left, value);
    }
    else
    {
        if (root->left == NULL && root->right == NULL)
        {
            struct node *temp = root->right;
            free(root);
            return temp;
        }
        else if (root->left == NULL)
        {
            struct node *temp = root->right;
            free(root);
            return temp;
        }
        else if (root->right == NULL)
        {
            struct node *temp = root->left;
            free(root);
            return temp;
        }
        else
        {
            struct node *temp = findMax(root->left);
            root->data = temp->data;
            root->left = deleteBST(root->left, temp->data);
        }
    }
    return root;
}
int main()
{
    root = insertBST(root, 10);
    insertBST(root, 2);
    insertBST(root, 5);
    insertBST(root, 15);
    insertBST(root, 13);
    insertBST(root, 1);
    insertBST(root, 20);
    insertBST(root, 7);
    printf("Postorder traversal of the binary search tree:\n");
    traverse(root);
    deleteBST(root, 10);
    printf("\nPostorder traversal after deleting 10:\n");
    traverse(root);
    printf("\n");

    return 0;
}
