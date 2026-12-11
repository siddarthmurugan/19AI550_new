# Ex.No: 10   Implementation of 2D Game Using AI Steering Behaviour
### DATE: 11/12/2026                                                                         
### REGISTER NUMBER : 212225230267
### AIM: 
To develop a game -------------------------in Unity 
### Algorithm:
```
1. Create a 2D game environment with a player,
   enemy, collectibles and boundary walls.

2. Configure the player with Rigidbody2D and
   implement keyboard-based movement.

3. Implement AI Seek Steering Behaviour so
   that the enemy continuously follows the player.

4. Place collectible crystals throughout the
   game environment and detect player collisions.

5. Update the score and crystal count whenever
   the player collects a crystal.

6. Reduce the player's lives when the enemy
   catches the player.

7. Display the winning message when all crystals
   are collected and the game-over message
   when all lives are lost.

8. Implement a restart mechanism and test
   the complete game.
```  
### Program:
```
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    public float moveSpeed = 5f;

    private Rigidbody2D rb;
    private Vector2 movement;

    void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float x = Input.GetAxisRaw("Horizontal");
        float y = Input.GetAxisRaw("Vertical");

        movement = new Vector2(x, y).normalized;
    }

    void FixedUpdate()
    {
        if (GameManager.Instance.GameEnded)
        {
            rb.linearVelocity = Vector2.zero;
            return;
        }

        rb.linearVelocity = movement * moveSpeed;
    }

    public void TakeDamage()
    {
        GameManager.Instance.PlayerHit();
    }
}
using UnityEngine;
using UnityEngine.SceneManagement;
using TMPro;

public class GameManager : MonoBehaviour
{
    public static GameManager Instance;

    public TMP_Text hudText;
    public TMP_Text messageText;

    public int totalCrystals = 8;
    public int lives = 3;

    private int collected = 0;
    private bool gameEnded = false;

    public bool GameEnded
    {
        get { return gameEnded; }
    }

    void Awake()
    {
        Instance = this;
        Time.timeScale = 1f;
    }

    void Start()
    {
        messageText.text = "";
        UpdateHUD();
    }

    void Update()
    {
        if (gameEnded && Input.GetKeyDown(KeyCode.R))
        {
            Time.timeScale = 1f;
            SceneManager.LoadScene(
                SceneManager.GetActiveScene().name
            );
        }
    }

    public void CollectCrystal()
    {
        if (gameEnded) return;

        collected++;
        UpdateHUD();

        if (collected >= totalCrystals)
        {
            EndGame(true);
        }
    }

    public void PlayerHit()
    {
        if (gameEnded) return;

        lives--;
        UpdateHUD();

        if (lives <= 0)
        {
            EndGame(false);
        }
    }

    void UpdateHUD()
    {
        hudText.text =
            "CRYSTALS: " + collected + "/" + totalCrystals +
            "     SCORE: " + (collected * 10) +
            "     LIVES: " + lives;
    }

    void EndGame(bool won)
    {
        gameEnded = true;

        if (won)
        {
            messageText.text =
                "YOU WIN!\nAll Crystals Collected!\nPress R to Restart";
        }
        else
        {
            messageText.text =
                "GAME OVER!\nThe Sentinel Caught You!\nPress R to Restart";
        }

        Time.timeScale = 0f;
    }
}
using UnityEngine;

public class CrystalCollectible : MonoBehaviour
{
    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            GameManager.Instance.CollectCrystal();
            Destroy(gameObject);
        }
    }
}

```
### Output:
INITIAL GAME SCENE

<img width="817" height="450" alt="image" src="https://github.com/user-attachments/assets/8fe2bd72-7c14-438a-ad78-273ca1337a4f" />


The player collecting crystals with the updated score

<img width="817" height="450" alt="image" src="https://github.com/user-attachments/assets/56d22456-a686-480f-a171-e55f890a1557" />


The Sentinel chasing the player.
  
<img width="817" height="450" alt="image" src="https://github.com/user-attachments/assets/7b9ce192-0bc2-436a-9a97-2ac1dc9a0685" />


The winning or game-over screen.
  
<img width="817" height="450" alt="image" src="https://github.com/user-attachments/assets/d56e325f-422f-4bd8-8973-394321a25c19" />

<img width="817" height="450" alt="image" src="https://github.com/user-attachments/assets/d8a37910-d7db-4497-8805-9b10c74f2a25" />


### Result:
Thus, the 2D Crystal Run game was successfully developed using Unity and adopted AI-based Seek Steering Behaviour for autonomous enemy movement.
