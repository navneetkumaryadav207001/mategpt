Model Architecture
    Position -> BT3 -> Embeddings 
    |                        |   
    |                        Projector (Trainable) 
    |                        |
    |----------------------->LLM -> Predictions(p)
    |                                           |
    |                                           |
    |                                           |
    |-> Stockfish -> CentiPawn Evaluation (e)-> Reward = 1/e-p

 Stage 1 SFT:
    Prompt: <position> <bt3_embedding_projection> <Generic_Master_Prompt>
    Target: <think> {Analysis from LICHESS} </think> Evaluation is {e}
    DataSet: Position BT3_Embeddings Eval ThinkBlock
    Tools: Prompt_GENERATOR(position, bt3_embedding_projection, prompt)
           Target_GENERATOR(Analysis_Text, evaluation)
           DataSet_Generator(n): Takes position from lichess puts them in bt3 and stockfish save n rows of data
           Training : Qlora Finetuning with Projector and LLM
    Model: Qwen-Instruct
Stage 2 GRPO:
    Prompt: <position> <bt3_emebedding_projection> <Master_Prompt>
    Reward Function: 1/e-p
    Model: Finetuned Qwen-Instruct


