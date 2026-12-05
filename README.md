# sendcodetopc

using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.UIElements;
using UnityEngine.SceneManagement;

public class PlayerController : MonoBehaviour
{
    public float thrustForce = 6f;
    public float maxSpeed = 10f;
    public float scoreMultiplier = 10f;
    public UIDocument uiDocument;
    private float elapsedTime = 0f;
    private float score = 0f;
    private Label scoreText;
    Rigidbody2D rb;
    public GameObject explosionEffect;
    public GameObject boosterFlame;
    private Button restartButton;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
        if (uiDocument != null)
            scoreText = uiDocument.rootVisualElement.Q<Label>("ScoreLabel");
        restartButton = uiDocument.rootVisualElement.Q<Button>("RestartButton");
        restartButton.style.display = DisplayStyle.None;
        restartButton.clicked += ReloadScene;
        uiDocument.rootVisualElement.Q<Label>("HighScoreLabel").style.display = DisplayStyle.None;

        if (boosterFlame != null)
            boosterFlame.SetActive(false);
    }

    void Update()
    {
        UpdateScore();
        MovePlayer();
    }

    void UpdateScore()
    {
        elapsedTime += Time.deltaTime;
        score = Mathf.FloorToInt(elapsedTime * scoreMultiplier);
        if (scoreText != null)
            scoreText.text = "Score: " + score;
    }

    void MovePlayer()
    {
        if (Mouse.current != null && Mouse.current.leftButton.wasPressedThisFrame)
        {
            boosterFlame.SetActive(true);
        }
        else if (Mouse.current != null && Mouse.current.leftButton.wasReleasedThisFrame)
        {
            boosterFlame.SetActive(false);
        }

        if (Mouse.current != null && Mouse.current.leftButton.isPressed)
        {
            // Calculate mouse direction
            Vector3 mousePos = Camera.main.ScreenToWorldPoint(Mouse.current.position.value);
            Vector2 direction = (mousePos - transform.position).normalized;

            // Move player in direction of mouse
            transform.up = direction;
            // Keep acceleration consistent when the Editor and Web build run
            // at different frame rates. The original feel is based on 60 FPS.
            rb.AddForce(direction * thrustForce * Time.deltaTime * 60f);

            if (rb.linearVelocity.magnitude > maxSpeed)
                rb.linearVelocity = rb.linearVelocity.normalized * maxSpeed;
        }
    }

    void OnCollisionEnter2D(Collision2D collision)
    {
        Instantiate(explosionEffect, transform.position, transform.rotation);
        restartButton.style.display = DisplayStyle.Flex;
        int highScore = Mathf.Max(PlayerPrefs.GetInt("HighScore", 0), (int)score);
        PlayerPrefs.SetInt("HighScore", highScore);
        PlayerPrefs.Save();
        var highScoreLabel = uiDocument.rootVisualElement.Q<Label>("HighScoreLabel");
        highScoreLabel.text = "Best: " + highScore;
        highScoreLabel.style.display = DisplayStyle.Flex;
        Destroy(gameObject);
    }

    void ReloadScene()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }

}
