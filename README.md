# Irene Alex Ramos | Applied AI & Robotics Portfolio

*Building practical AI with roots in animal care, security, and real-world problem solving.*

## Hi, I'm Alex

I'm an Applied AI and Robotics student at Houston Community College with a growing focus on computer vision, machine learning, and robotics.

My path into technology has not been completely traditional. Before focusing on AI, I worked in veterinary care and physical security. Those experiences still shape the kinds of problems I want to solve. I am especially interested in technology that can help animals, improve safety, support people, and work responsibly in the real world.

This portfolio follows what I am learning as I build those skills. It includes completed coursework, runnable Jupyter notebooks, honest reflections, documented results, and projects that are still growing. I do not expect every experiment to be perfect—the mistakes, unexpected results, and improvements are part of the story too.

## What I'm Working Toward

My goal is to build a career that combines AI, computer vision, and eventually robotics. I enjoy taking a problem from an idea to a working experiment, comparing approaches, and figuring out why a model behaves the way it does. Over time, I want to apply those skills to animal care, safety, and other problems that matter outside of the classroom.

## Featured Work

| Project | What I did | Selected result |
| --- | --- | --- |
| [Gnasher Group — ITAI 1378 final](https://github.com/IreneAlexRamos/itai1378-project) | Trained and evaluated EfficientNet-B0 for seven AKC dog groups, preserved a pretrained baseline, and analyzed abstentions | V2: 90.19% top-1, 89.43% final-decision on 1,050 test images; V1: 97.14% top-1 on the same split |
| [CNN: Chihuahua vs. Muffin](Computer-Vision-ITAI-1378/06-CNN-Chihuahua-vs-Muffin/) | Built and evaluated a PyTorch convolutional neural network on a difficult two-class image task | 90.0% final validation accuracy; 100% peak accuracy on the small validation set |
| [Classical ML Face Recognition](Computer-Vision-ITAI-1378/04-Classical-ML-Face-Recognition/) | Compared HOG and LBP features with SVM and Random Forest classifiers | SVM + HOG reached 96.3% validation accuracy with the smallest observed generalization gap |
| [Object Detection and Segmentation](Computer-Vision-ITAI-1378/07-Object-Detection-and-Segmentation/) | Used YOLO11 and SAM 2 for detection and segmentation, then explored evaluation and fine-tuning | COCO8 learning exercise reached 0.844 mAP50 after five epochs |
| [Vision Transformers and VLMs](Computer-Vision-ITAI-1378/08-Vision-Transformers-and-VLMs/) | Used SmolVLM for image questions, accessibility alt text, chart reading, and a product-description audit | Correctly read two chart answers but reversed the April-to-May trend; documented prompt-dependent product descriptions |

> Metrics are reported from the saved notebook outputs. Small classroom datasets are useful for learning, but these results should not be interpreted as production benchmarks.

## What These Projects Taught Me

- **A better model starts with understanding the problem.** My first dense neural-network experiments on Chihuahua-versus-muffin images reached only about 57–60% validation accuracy. Moving to a CNN made the importance of spatial image features much more concrete and improved the final validation result to 90%.
- **The most complicated approach is not always the best one.** In the classical face-recognition exercise, SVM with HOG features produced the strongest validation result and the smallest observed generalization gap among the tested combinations.
- **Metrics need context.** Small datasets can be useful for testing a pipeline, but high scores on them do not automatically mean a model is ready for the real world. Learning to question results has become just as important to me as improving them.
- **Computer vision involves trade-offs.** Detection and segmentation work helped me see how confidence thresholds, recall, precision, speed, and the cost of missed hazards affect real safety decisions.

## Gnasher Group — Computer Vision Final

My veterinary-care experience inspired this single-photo AKC dog-group classifier. The final implementation uses a seven-output EfficientNet-B0 trained with transfer learning on Stanford Dogs. The project reports results for a custom test split, compares V2 to the preserved pretrained baseline, and explains where the model struggles. V2 exceeded my original 85% accuracy target but did not surpass V1's 97.14% top-1 accuracy on the same 1,050-image split. V1 abstained 42 times and V2 abstained 23. The 8.12 ms Tesla T4 measurement covers only the model forward pass. In my December 2 narrated demo, a Pug returned Toy at 99.7%, while a Pekingese returned Uncertain (Working 34.2%, Toy 33.7%); these individual live examples are separate from the formal benchmark. [Watch the 3:39 system demo](https://drive.google.com/file/d/1uvPSsSBXHVt16BdtcpJZZ5wPZEB4tkhF/view?usp=drive_link) · [Watch the narrated slide presentation (approximately 7 minutes)](https://drive.google.com/file/d/1-RstxfAIr4F4qOzrZ5GCcfMkixa70Zrc/view) · [Final 12-slide PDF](https://github.com/IreneAlexRamos/itai1378-project/blob/main/docs/FP_Ramos_Irene_ITAI1378.pdf) · [Final implementation and evidence](https://github.com/IreneAlexRamos/itai1378-project) · [Original Midterm Blueprint](Computer-Vision-ITAI-1378/08-Gnasher-Group-Midterm/)

## Technical Skills

- **Programming and workflow:** Python, Jupyter Notebook, Google Colab, Git, GitHub
- **Machine learning:** supervised learning, feature engineering, train/validation/test splits, cross-validation, overfitting analysis, model evaluation
- **Computer vision:** image processing, HOG, LBP, CNNs, object detection, instance segmentation, Vision Transformers, vision-language models
- **Libraries and frameworks:** PyTorch, Torchvision, OpenCV, NumPy, scikit-learn, scikit-image, Pillow, Matplotlib, Ultralytics, Hugging Face Transformers
- **Models and tools:** EfficientNet-B0, YOLO11, SAM 2, SmolVLM

## Coursework

### [Computer Vision and AI — ITAI 1378](Computer-Vision-ITAI-1378/)

This course took me from the basic structure of digital images through color models, OpenCV processing, classical feature extraction, supervised machine learning, convolutional neural networks, object detection, image segmentation, and responsible evaluation.

The course folder contains every completed artifact included in this portfolio, including the original `.ipynb` notebooks with their saved outputs. Additional courses and projects will be added as I continue through the Applied AI and Robotics program.

## Running the Notebooks

I completed these notebooks in Google Colab and kept their saved outputs so the results can be reviewed without rerunning every experiment.

1. Open a project folder and select its `.ipynb` file.
2. Download the notebook or open it in Google Colab.
3. Follow the project README for input files, runtime and installation.
4. Run the notebook sections in order.

For a local environment, use Python 3.10+ and install the shared dependencies:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Some notebooks use Colab-specific helpers or download model weights at runtime, so Colab is the recommended environment.

## Contact

- Email: [IreneRamos1995@yahoo.com](mailto:IreneRamos1995@yahoo.com)
- LinkedIn: [linkedin.com/in/irene-alex-ramos-360974317](https://www.linkedin.com/in/irene-alex-ramos-360974317)
- GitHub: [github.com/IreneAlexRamos](https://github.com/IreneAlexRamos)

## Attribution

Several assignments began with instructor- or tutorial-provided lab templates and were completed with my code, experiments, outputs, and written reflections. Dataset, framework, and tutorial credits are listed in [ATTRIBUTION.md](ATTRIBUTION.md) and in the notebooks themselves.

### AI Assistance Disclosure

I used ChatGPT to help organize this portfolio, improve README wording and formatting, and extract visualizations from my completed notebooks. The underlying coursework, code, experiments, outputs, analysis, and reflections are my own. I reviewed and understand all content included in this portfolio.
